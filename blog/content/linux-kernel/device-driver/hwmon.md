---
title: Hwmon Subsystem
---

# the Linux hwmon subsystem: how drivers expose sensors

## Introduction

The hwmon subsystem lets a driver expose a chip's temperatures, voltages, fans and power readings as plain files that any tool can read, without inventing a new interface for each chip. If you write a driver for a temperature sensor, a voltage monitor or a fan controller, hwmon is almost always where it belongs.

This post explains how the subsystem works: what the core provides, how a driver describes its hardware, the three callbacks the core uses, and how a driver registers. The code snippets are generic sketches, not tied to any one chip.

## What the hwmon subsystem is

hwmon is the kernel's hardware monitoring framework: a core in `drivers/hwmon/` that turns a driver's description of a chip into a standard set of sysfs files under `/sys/class/hwmon/hwmonN/`. The file names and units are fixed by the kernel's sysfs ABI ([`Documentation/hwmon/sysfs-interface.rst`](https://docs.kernel.org/hwmon/sysfs-interface.html)), so userspace tools such as `lm-sensors`, `sensors`, fan daemons and monitoring agents work on any chip without chip-specific code.

Three rules of that ABI shape everything a driver does:

- Attribute names are `<type><index>_<attribute>`, for example `temp1_input`, `temp1_max`, `temp1_max_hyst`.
- Units are fixed: temperatures in millidegrees Celsius, voltages in millivolts, fan speeds in RPM. A driver converts raw register values and never leaks chip units.
- `_input` files are read-only measurements, while limits such as `_max` are usually read-write. For more details check the [offical docs](https://docs.kernel.org/hwmon/sysfs-interface.html#temperatures) .

The core can also bridge to the thermal framework. A driver opts in with the `HWMON_C_REGISTER_TZ` chip flag, and if the device tree then describes a thermal zone for the sensor, the same temperature feeds cooling policy with no extra driver code.

## How the pieces fit together

A hwmon driver sits between the hwmon core above it and a bus layer below it, and the core calls the driver, never the reverse. The chip-specific work happens in the highlighted layer.

{{< image src="linux-kernel/hwmon-subsystem.png" alt="Description" title="hwmon-subsystem" loading="lazy" >}}
*Diagram: A sysfs access passes through four layers on its way to the hardware (request path · 5 layers)*

When userspace reads `temp1_input`, the core finds the matching attribute and calls the driver's `read` callback with the sensor type, the attribute and the channel number. The driver fetches the value from the hardware over whatever bus it uses, converts it to the ABI's units and returns it. A driver attaches to the core by calling `devm_hwmon_device_register_with_info()` once, usually from its probe function.

## Describing a chip: channel info

A driver tells the core what its hardware offers by declaring a NULL-terminated array of `struct hwmon_channel_info`. Each entry names a sensor type and lists one bitmask of attributes per channel, and the *core builds the sysfs files from that array alone*.\


> see: [include/linux/hwmon.h](https://elixir.bootlin.com/linux/v7.2.2/source/include/linux/hwmon.h)

```c
static const struct hwmon_channel_info *const foo_info[] = {
	HWMON_CHANNEL_INFO(chip, HWMON_C_REGISTER_TZ),
	HWMON_CHANNEL_INFO(temp,
			   HWMON_T_INPUT | HWMON_T_MAX | HWMON_T_CRIT,
			   HWMON_T_INPUT),
	HWMON_CHANNEL_INFO(in, HWMON_I_INPUT),
	HWMON_CHANNEL_INFO(fan, HWMON_F_INPUT),
	NULL
};
```

This array describes a chip with two temperature channels, one voltage and one fan. The first `temp` argument is channel 1 with three attributes, and the second is channel 2 with one. The core turns that into `temp1_input`, `temp1_max`, `temp1_crit`, `temp2_input`, `in0_input` and `fan1_input`.

The sensor types follow the sysfs ABI:

| Type | Prefix | Typical attributes | Unit |
| --- | --- | --- | --- |
| `temp` | `temp1`, `temp2`, … | `input`, `max`, `max_hyst`, `crit`, `label`, `enable` | millidegrees Celsius |
| `in` | `in0`, `in1`, … | `input`, `min`, `max`, `label` | millivolts |
| `curr` | `curr1`, … | `input`, `max` | milliamps |
| `power` | `power1`, … | `input`, `max` | microwatts |
| `fan` | `fan1`, … | `input`, `min`, `target` | RPM |
| `pwm` | `pwm1`, … | `input`, `enable` | duty cycle 0 to 255 |
| `chip` | none | `register_tz`, `update_interval` | device-wide flags |

Note that voltage channels count from 0 while the other types count from 1, because most data sheets use this. The `chip` entry carries device-wide settings and normally creates no file of its own.

The array is paired with the operations table in a `struct hwmon_chip_info`, which is what the driver finally hands to the core:

```c
static const struct hwmon_chip_info foo_chip_info = {
	.ops  = &foo_hwmon_ops,
	.info = foo_info,
};
```

## The three callbacks

> see: [code example](https://github.com/ankitkhushwaha/linux-i2c-temp-driver)

The core never learns what the hardware does; it only calls functions the driver supplies in `struct hwmon_ops`. Every sysfs access reaches the driver as a `(type, attr, channel)` triple, so each callback is typically a `switch` over that triple.

```
static const struct hwmon_ops foo_hwmon_ops = {
	.is_visible = foo_is_visible,
	.read       = foo_read,
	.write      = foo_write,
	.read_string = foo_read_string,	/* optional */
};
```

### is\_visible: which files exist and who may use them

```c
umode_t foo_is_visible(const void *drvdata, enum hwmon_sensor_types type,
		       u32 attr, int channel);
```

The core calls `is_visible` once per attribute named in the channel info while it creates the files. Returning 0 hides the attribute, and returning a mode creates the file with those permissions. This lets one driver serve a whole chip family: a variant without a critical limit simply returns 0 for `hwmon_temp_crit`.

```
static umode_t lm75_is_visible(const void *drvdata,
			       enum hwmon_sensor_types type, u32 attr,
			       int channel)
{
	switch (type) {
	case hwmon_temp:
		switch (attr) {
		case hwmon_temp_input:
			return 0444;	/* measurement: read-only */
		case hwmon_temp_enable:
		case hwmon_temp_max:
		case hwmon_temp_max_hyst: /* limits: read-write */
			return 0644;
		default:
			break;
		}
		break;
	default:
		break;
	}
	return 0;
}

```

### read: hardware to ABI units

```
int foo_read(struct device *dev, enum hwmon_sensor_types type,
	     u32 attr, int channel, long *val);
```

Every `cat` of an attribute file ends up here. The driver reads the right register for the requested attribute, converts the raw value into the ABI's unit (millidegrees, millivolts, RPM) and stores it in `*val`. It returns 0 on success or a negative errno, which sysfs passes straight to userspace. A common choice is `-ENODATA` when a reading is temporarily unavailable, for example while a sensor is powered down.

Example:

```
static int lm75_read(struct device *dev, enum hwmon_sensor_types type, u32 attr,
		     int channel, long *val)
{
	struct lm75_priv *data = dev_get_drvdata(dev);
	unsigned int wait, regval;
	int ret, reg;

	switch (type) {
	case hwmon_temp:
		switch (attr) {
		case hwmon_temp_enable:
			*val = (data->conf) ? 0 : 1;
			return 0;
		case hwmon_temp_input:
			if (data->conf & LM75_SHUTDOWN)
				return -ENODATA;
			reg = LM75_REG_TEMP;
			break;
		case hwmon_temp_max:
			reg = LM75_REG_OS;
			break;
		case hwmon_temp_max_hyst:
			reg = LM75_REG_HYST;
			break;
		default:
			return -EINVAL;
		}
		break;
	default:
		return -EINVAL;
	}

	ret = regmap_read(data->regmap, reg, &regval);
	if (ret)
		return ret;

	*val = lm75_reg_to_mc(regval);
	return 0;
}
```

### write: ABI units to hardware

```c
int foo_write(struct device *dev, enum hwmon_sensor_types type,
	      u32 attr, int channel, long val);
```

Writing a file calls `write` with the already-parsed number. The driver validates it, converts it back to the chip's format and programs the register. The usual convention for limits is to clamp rather than reject, so out-of-range input saturates at what the chip supports:

```c
val = clamp_val(val, FOO_TEMP_MIN, FOO_TEMP_MAX);
```

Inside all three callbacks, `dev_get_drvdata(dev)` returns the pointer given at registration, which is where a driver keeps its bus handle and state. The core does not serialize callbacks, so concurrent reads and writes from different processes can overlap and any shared state needs the driver's own lock.

Text attributes such as `temp1_label` use an optional fourth callback, `read_string`, which returns a `const char *` instead of a number.

Example:

```
static int lm75_write(struct device *dev, enum hwmon_sensor_types type,
		      u32 attr, int channel, long val)
{
	struct lm75_priv *data = dev_get_drvdata(dev);
	int temp, reg, ret;

	switch (type) {
	case hwmon_temp:
		switch (attr) {
		case hwmon_temp_enable:
			if (val != 0 && val != 1)
				return -EINVAL;
			ret = lm75_reset(data, !val);
			if (ret)
				return ret;
			return 0;
		case hwmon_temp_max:
			reg = LM75_REG_OS;
			break;
		case hwmon_temp_max_hyst:
			reg = LM75_REG_HYST;
			break;
		default:
			return -EINVAL;
		}
		break;
	default:
		return -EINVAL;
	}

	temp = clamp_val(val, LM75_TEMP_MIN, LM75_TEMP_MAX);
	temp = DIV_ROUND_CLOSEST(temp << 1, 1000) << 7;

	return regmap_write(data->regmap, reg, temp);
}
```

## Registering with the core

A hwmon driver is a normal bus driver (I2C, SPI, platform and so on) that registers one extra device from its probe function. The bus core matches the device and calls probe, and probe finishes by handing the core its description:

```c
struct device *hwmon_dev;

hwmon_dev = devm_hwmon_device_register_with_info(dev, "foo", priv,
						 &foo_chip_info, NULL);
return PTR_ERR_OR_ZERO(hwmon_dev);
```

The arguments are:

1. The parent device, usually the bus device that probe received.
2. The chip name, shown in `/sys/class/hwmon/hwmonN/name` and used by `lm-sensors`. It must not contain `-`, `*` or whitespace.
3. The driver data pointer, returned later by `dev_get_drvdata()` in every callback.
4. The `hwmon_chip_info` holding the ops table and the channel array.
5. An optional NULL-terminated list of extra sysfs attribute groups for anything the standard ABI does not cover.

The `devm_` variant ties the hwmon device's lifetime to the parent, so the core unregisters it automatically when the parent device is removed and the driver needs no explicit cleanup call.

### What the core does for you

Once registered, the core allocates the `hwmonN` index, creates the attribute files named by the channel info, applies the modes from `is_visible`, enforces ABI naming and, if `HWMON_C_REGISTER_TZ` is set, registers a thermal zone for each temperature channel. None of that appears in driver code, which is the main reason new drivers should use the `with_info` API instead of the older style of declaring `sensor_device_attribute` arrays by hand.

A driver that is meant for the mainline kernel also needs a `Kconfig` entry and `Makefile` line under `drivers/hwmon/`, a device-tree binding if it matches by compatible string, and a short document under `Documentation/hwmon/`.

## Using hwmon from userspace

Every registered chip appears as a directory under `/sys/class/hwmon/`. The `name` file identifies the driver, and the remaining files follow the `<type><index>_<attribute>` pattern, so scripts can find a sensor by name instead of by its changing `hwmonN` number.

```sh
for d in /sys/class/hwmon/hwmon*; do echo "$d: $(cat $d/name)"; done

cat /sys/class/hwmon/hwmon0/temp1_input     # millidegrees, e.g. 42000 = 42.0 C
echo 85000 > /sys/class/hwmon/hwmon0/temp1_max   # set a limit (needs root)
```

Because the units and names are fixed by the ABI, generic tools work with no per-chip code. `sensors` from `lm-sensors` reads these files and formats them.&#32;

Two behaviours are worth knowing:

- The `hwmonN` index depends on probe order and can change between boots. Match on the `name` file, or on the `device` symlink, which points at the parent bus device.
- Reads can fail. A file whose hardware is temporarily unavailable returns an error such as `ENODATA`, so scripts should check the exit status of `cat` rather than assume a number.

## Takeaways

1. A hwmon driver is a description plus three callbacks. Declare channels in `hwmon_channel_info`, set permissions in `is_visible`, and implement `read` and `write`.
2. The core owns the ABI. File names, units, index numbering and the thermal-zone bridge come from the framework, so chip details stay inside the driver and userspace tools stay generic.
3. The driver is a bus driver first. Probe sets up the bus access and private state, and registering with hwmon is its last step.
4. Initialise everything before registering, because the files are live immediately and callbacks may run concurrently.

To go deeper, read `Documentation/hwmon/hwmon-kernel-api.rst` for the in-kernel API and `Documentation/hwmon/sysfs-interface.rst` for every attribute and its unit, then browse a few small drivers under `drivers/hwmon/` to see the same pattern applied to real chips.
