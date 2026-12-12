---
title: sysfs interface
---

# sysfs in Linux drivers: read and write operations

## What sysfs is

sysfs lets a driver expose kernel values to user space as small files under `/sys`.

Inside `/sys` Each directory stands for a kernel object, and each file in it is an **attribute**. An attribute should be ASCII text, ideally with one value per file. The [kernel's sysfs documentation](https://docs.kernel.org/filesystems/sysfs.html) has the full rules.

## The show and store callbacks

A device attribute has two callbacks: `show` handles reads and `store` handles writes.

```c
ssize_t (*show)(struct device *dev, struct device_attribute *attr,
		char *buf);
ssize_t (*store)(struct device *dev, struct device_attribute *attr,
		 const char *buf, size_t count);
```

| Callback | Triggered by | Your job | Return value |
| --- | --- | --- | --- |
| `show` | `cat value` | Format the value into `buf` with `sysfs_emit()` | Bytes written to `buf` |
| `store` | `echo 42 > value` | Parse and validate `buf`, then save it | `count` on success, or a negative error |

The `DEVICE_ATTR_*` macros tie a file name to these functions by naming convention:

| Macro | Mode | Functions expected for `value` |
| --- | --- | --- |
| `DEVICE_ATTR_RO(value)` | 0444 | `value_show` |
| `DEVICE_ATTR_WO(value)` | 0200 | `value_store` |
| `DEVICE_ATTR_RW(value)` | 0644 | `value_show`, `value_store` |

## A complete example module

This module creates a platform device with one read-write file, `value`. Save it as `sysfs_demo.c`.

```c
#include <linux/module.h>
#include <linux/platform_device.h>
#include <linux/sysfs.h>

static int demo_value;
static struct platform_device *demo_pdev;

/* read: cat value */
static ssize_t value_show(struct device *dev,
			  struct device_attribute *attr, char *buf)
{
	return sysfs_emit(buf, "%d\n", READ_ONCE(demo_value));
}

/* write: echo 42 > value */
static ssize_t value_store(struct device *dev,
			   struct device_attribute *attr,
			   const char *buf, size_t count)
{
	int val, ret;

	ret = kstrtoint(buf, 10, &val);
	if (ret)
		return ret;

	WRITE_ONCE(demo_value, val);
	return count;
}
static DEVICE_ATTR_RW(value);

static struct attribute *demo_attrs[] = {
	&dev_attr_value.attr,
	NULL
};
ATTRIBUTE_GROUPS(demo);

static struct platform_driver demo_driver = {
	.driver = {
		.name = "sysfs_demo",
		.dev_groups = demo_groups,
	},
};

static int __init demo_init(void)
{
	int ret = platform_driver_register(&demo_driver);

	if (ret)
		return ret;

	demo_pdev = platform_device_register_simple("sysfs_demo",
						    PLATFORM_DEVID_NONE,
						    NULL, 0);
	if (IS_ERR(demo_pdev)) {
		platform_driver_unregister(&demo_driver);
		return PTR_ERR(demo_pdev);
	}
	return 0;
}

static void __exit demo_exit(void)
{
	platform_device_unregister(demo_pdev);
	platform_driver_unregister(&demo_driver);
}

module_init(demo_init);
module_exit(demo_exit);
MODULE_LICENSE("GPL");
MODULE_DESCRIPTION("sysfs read/write demo");
```

Setting `dev_groups` lets the driver core create the file when the driver binds and remove it on unbind. You need no `device_create_file()` calls or cleanup code for them.

## Build and test it

Put this `Makefile` next to the source file. The recipe lines must start with a tab.

```make
obj-m += sysfs_demo.o
KDIR ?= /lib/modules/$(shell uname -r)/build

all:
	$(MAKE) -C $(KDIR) M=$(PWD) modules

clean:
	$(MAKE) -C $(KDIR) M=$(PWD) clean
```

Then load the module and try both operations:

```bash
make
sudo insmod sysfs_demo.ko
cd /sys/devices/platform/sysfs_demo

cat value                      # 0
echo 42 | sudo tee value       # write
cat value                      # 42
echo abc | sudo tee value      # fails: Invalid argument

cd ~
sudo rmmod sysfs_demo
```

## Current interfaces: device, driver and bus

sysfs has attribute types for devices, device drivers and buses. Each has its own callback signatures, declaring macros and create or remove functions. All are available through `<linux/device.h>`, and the [kernel's sysfs documentation](https://docs.kernel.org/filesystems/sysfs.html#current-interfaces) lists them.

| Level | Attribute type | Declare with | Create and remove | Typical path |
| --- | --- | --- | --- | --- |
| Device | `struct device_attribute` | `DEVICE_ATTR_RO/WO/RW` | `device_create_file()`, `device_remove_file()` | `/sys/devices/...` |
| Driver | `struct driver_attribute` | `DRIVER_ATTR_RO/WO/RW` | `driver_create_file()`, `driver_remove_file()` | `/sys/bus/<bus>/drivers/<driver>/` |
| Bus | `struct bus_attribute` | `BUS_ATTR_RO/WO/RW` | `bus_create_file()`, `bus_remove_file()` | `/sys/bus/<bus>/` |

### Device attributes

Use these for a value that belongs to one device, as in the example module above.

```c
ssize_t (*show)(struct device *dev, struct device_attribute *attr, char *buf);
ssize_t (*store)(struct device *dev, struct device_attribute *attr,
		 const char *buf, size_t count);
```

### Driver attributes

Use these for a setting shared by every device that the driver handles, such as a debug level.

```c
static int debug_level;

static ssize_t debug_level_show(struct device_driver *drv, char *buf)
{
	return sysfs_emit(buf, "%d\n", debug_level);
}

static ssize_t debug_level_store(struct device_driver *drv,
				 const char *buf, size_t count)
{
	int ret = kstrtoint(buf, 10, &debug_level);

	return ret ? ret : count;
}
static DRIVER_ATTR_RW(debug_level);
```

Create the file with `driver_create_file(&demo_driver.driver, &driver_attr_debug_level)` after registering the driver, or list it in the driver's `.groups`.

### Bus attributes

Use these for information about a whole bus type. Only the code that defines a bus normally adds them. Recent kernels pass the bus as a `const` pointer.

```c
static ssize_t version_show(const struct bus_type *bus, char *buf)
{
	return sysfs_emit(buf, "1.0\n");
}
static BUS_ATTR_RO(version);
```

Create it with `bus_create_file(&demo_bus_type, &bus_attr_version)` after `bus_register()`.

## Rules and pitfalls

- **Use `sysfs_emit()` in `show`.** It is aware of buffer limited to one page, unlike a bare `sprintf()`.
- **Return `count` from `store`.** A smaller value makes user space write the rest again, and returning 0 can loop, prefer to return value retured by `sysfs_emit()`.
- **Validate all input.** Use `kstrtoint()`, `kstrtobool()` or `sysfs_streq()`, and check the allowed range.
- **Protect shared state.** `READ_ONCE` and `WRITE_ONCE` suit this single integer. Use a mutex when several fields or a hardware access must stay consistent.
- **Avoid world-writable files.** Mode 0644 lets only the owner, root, write.
- **Create files through groups.** Files added late in `probe` can appear after user space has already been told about the device.
