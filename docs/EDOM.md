# EDOM (Numerical argument out of domain, errno 33)

EDOM signals that a function received an argument outside the set of values its mathematics allows, so no meaningful result exists.

## What the number refers to

The value is 33 on Linux and macOS. It belongs to the family of errors that the C math library uses to report bad inputs, alongside ERANGE for results that cannot be represented. The name is historical: "domain" refers to the input set of a mathematical function, not to network or DNS domains.

## Which functions report it

Typical sources are functions declared in math.h. The square root of a negative number, the logarithm of a negative number, and inverse trigonometric functions given an argument beyond their range all count. A pole, such as the logarithm of zero, is a separate case: the C standard classifies it as a range error, so it sets ERANGE instead.

The standard leaves some detail to the implementation. Whether a math function sets errno at all depends on math_errhandling, which may report MATH_ERRNO, MATH_ERREXCEPT, or both. Compilers can also be told to skip errno for speed, so the reliable signal is sometimes the floating-point exception flag rather than errno.

## Typical triggers

Unvalidated input is the usual cause. Code that takes a user value and passes it to sqrt or log without a range check will hit EDOM on the first malformed entry. A more surprising case comes from rounding. A correlation computed as a dot product can land at 1.0000000002, and acos of that value is outside the domain even though the mathematics says the answer should be zero. Clamping the argument to the allowed interval before the call removes the problem.

## Checking in C

Clear the floating-point flags, call the function, and then test both channels. The code below treats either signal as a domain failure and clamps the value before retrying the call.

```c
#include <errno.h>
#include <fenv.h>
#include <math.h>
#include <stdio.h>

double safe_acos(double x)
{
    if (x > 1.0) x = 1.0;
    if (x < -1.0) x = -1.0;
    errno = 0;
    feclearexcept(FE_ALL_EXCEPT);
    double r = acos(x);
    if (errno == EDOM || fetestexcept(FE_INVALID))
        fprintf(stderr, "acos: %g is outside [-1, 1]\n", x);
    return r;
}
```

## Python behaviour

Python's math module does its own domain checks and raises ValueError with the message "math domain error" instead of exposing errno. math.sqrt(-1), math.log(0), and math.acos(1.0000000002) all raise ValueError, so a handler written for OSError will never see them. NumPy takes the other route: it returns nan and emits a RuntimeWarning, which means a silent nan can flow through a pipeline unless warnings are promoted to errors. Choose the handler for the library in use, and clamp inputs in either case.

## Designing a library boundary

A library that exposes mathematical functions to other code should not hand its callers a bare errno to interpret. The cleaner design checks the domain itself, returns a status code or an error value, and documents the accepted interval in the function's header comment. That behaviour holds whether the underlying math library sets errno, raises the floating-point flag, or does neither.

Tolerance is a separate question. A value such as 1.0000000002 is not an error in any practical sense; it is rounding noise left by an upstream calculation. Accepting a small epsilon beyond the interval and clamping the argument is usually the right policy, but the epsilon should be a named constant with a comment giving its origin, so a reviewer can judge whether it is too generous.

Integer-only code never reaches this path, because integer arithmetic has no domain in the floating-point sense. Division by zero on integers is a separate hazard with its own handling. Keep the two cases apart in review, since people often group them under the single word "domain" when they discuss errors.
