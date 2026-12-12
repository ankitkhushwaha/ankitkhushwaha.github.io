---
title: Integer Conversion
---

# Passing Integers and Pointers Through `void *` in C

In C, `void *` is commonly used in callback functions to pass generic data. 
In many situation, You can pass a small integer through an API that only accepts a void *, without allocating memory for it. Thread arguments and driver private data are common examples. However, there are two different situations that developers should understand:

1. Passing an integer value by encoding it as a pointer.
2. Passing the address of an integer variable.

Although both use `void *`, their retrieval methods are different.

## 1. Passing an integer as `void *`

Suppose we want to pass an integer ID to a callback function without allocating memory for it.

```c
int id = 42;

void *data = (void *)(long)id;
```

Here, we convert the integer into a pointer value. We are not passing the address of `id`.

We can retrieve the original integer by converting the pointer back:

```c
static void my_callback(void *data)
{
    int id = (int)(long)data;

    printf("ID: %d\n", id);
}
```

Calling the callback:

```c
my_callback((void *)(long)42);
```

**Why shouldn't we use `*(int *)data` here?**

Because `data` does not contain the address of an integer. It contains an integer value encoded as a pointer.

Dereferencing it would attempt to read memory at an address represented by that integer, which is incorrect and may cause a segmentation fault.

On Linux, this integer-to-pointer conversion is a common convention for passing small integer IDs through callback arguments.

## 2. Passing the address of an integer as `void *`

Now consider a different situation:

```c
int value = 42;

void *data = &value;
```

This time, `data` contains the actual memory address of `value`.

We can retrieve the integer by dereferencing the pointer:

```c
static void my_callback(void *data)
{
    int value = *(int *)data;

    printf("Value: %d\n", value);
}
```

Calling the callback:

```c
int value = 42;

my_callback(&value);
```

Here, `(int *)data` converts the generic pointer into an integer pointer, and `*` accesses the integer stored at that address.

The original variable must remain alive while the callback uses its address.

## 3. Understanding the difference

| Operation | Integer encoded as pointer | Address of integer |
|---|---|---|
| Passing | `(void *)(long)id` | `&id` |
| Retrieving | `(int)(long)data` | `*(int *)data` |
| Contains | Integer value encoded as pointer | Actual memory address |
| Dereferencing | Incorrect | Correct |
| Allocating memory | Not required | Not required for an existing variable |
