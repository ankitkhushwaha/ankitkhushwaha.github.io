---
title: Inline Functions
---

# Inline Functions in C

An inline function is one whose body the compiler may paste into the caller instead of making a call. You get the readability and type safety of a function, often without the call overhead.

```c
static inline int square(int x)
{
    return x * x;
}

int area = square(side);   /* may compile to: side * side */
```

## It is a hint, not a command

The compiler decides what to inline, based on size, context and optimisation level. It can ignore your `inline`, and it can inline functions you never marked.

The keyword also affects linkage, and this catches people out. Consider:

```c
inline int sq(int x) { return x * x; }

int main(void) { return sq(3) - 9; }
```

Under C11 inline semantics, there is a distinction between:

- An **inline definition**: provides a function body that can be used for inline substitution.
- An **external definition**: provides the actual externally callable function implementation.

\
With `gcc -std=c11 -O2` this builds because it paste the function instead of calling function `s``q` . With `-O0` it fails with `undefined reference to 'sq``'`, because  function `'sq'` is defined as for inline substitution, rather than externally callable function.\
\
In C99 and later, a plain `inline` definition does not by itself create a callable external function. When GCC chooses not to inline, the linker finds nothing to call.

The fix is usually `static inline`, which gives each source file its own private copy if one is needed. Use it for helpers in headers.

Older GNU C (`gnu89`) behaves differently: a plain `inline` definition in a header is emitted in every file, causing duplicate symbol errors. The Linux kernel uses these GNU semantics, but `static inline` is safe either way.

## Inline functions vs macros

Kernel community prefer an inline function to a function-like macro whenever a function can do the job.

```c
#define SQUARE(x) ((x) * (x))
static inline int square(int x) { return x * x; }

int i = 3;
SQUARE(i++);   /* undefined behaviour: i is modified twice */

int j = 3;
square(j++);   /* returns 9, j becomes 4 */
```

|  | Macro | Inline function |
| --- | --- | --- |
| Type checking | None | Yes |
| Argument evaluation | Once per use in the body | Exactly once |
| Debugging | Hard to step into | Behaves like a function |
| Works with any type | Yes | No, types are fixed |

Macros still earn their place when you need type-generic code, stringification or access to the caller's `__LINE__`.

## When to use it, and when not to

Inline small functions where the call would cost about as much as the work.

**Good candidates**

- Getters, wrappers and simple arithmetic of one to three lines.
- Small helpers defined in headers, as `static inline`.
- Empty stubs for features switched off at compile time:

```c
#ifdef ENABLE_LOGGING
void log_event(const char *msg);
#else
static inline void log_event(const char *msg) { (void)msg; }
#endif
```

Callers need no `#ifdef`, arguments are still type-checked, and the optimiser removes the empty call.

**Poor candidates**

- Large functions. Copying them bloats the binary and can hurt the instruction cache.
- Larger functions called from many places, for the same reason.
- `static` functions with a single caller. Optimising compilers usually inline these on their own.

The Linux kernel coding style calls overuse ["the inline disease"](https://www.kernel.org/doc/html/latest/process/coding-style.html). Measure before assuming `inline` makes code faster.

## Taking control

GCC and Clang offer attributes for the cases where a hint is not enough. These are compiler extensions, not standard C.

```c
static inline __attribute__((always_inline)) void cpu_relax_hint(void) { /* ... */ }

static __attribute__((noinline)) void report_error(int code) { /* ... */ }
```

- `always_inline` inlines even without optimisation. Use it when correctness depends on it, such as kernel code that must not call out.
- `noinline` forces a real call. It helps with debugging, clearer stack traces and keeping rarely used code out of hot paths.

The kernel shortens these to `__always_inline` and `noinline`.

## The short version

Write `static inline` for tiny helpers, leave most other decisions to the compiler, and force the issue only when you have a measured or functional reason.
