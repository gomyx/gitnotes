# ENOPROTOOPT (Protocol not available, errno 42)

ENOPROTOOPT is returned when a socket option name is unknown to the protocol layer that received it.

## Values and naming

The value is 42 on macOS and 92 on Linux. The message reads "Protocol not available", which describes the option being unavailable rather than the protocol being missing. The distinction matters: the protocol is present, but this particular option is not defined at this level on this kernel.

## When the option is missing

Two conditions produce the error. The first is a name that the system does not define at all, which usually points to a portability gap. The second is an option that exists in one kernel but not in another, or that depends on a module or build setting that is absent. Both cases appear during setsockopt and getsockopt calls, and both are reported without any other side effect, so the socket remains usable.

Keepalive tuning is the classic example. Linux exposes the idle time before the first probe as TCP_KEEPIDLE. macOS does not define that name; it sets the idle time through TCP_KEEPALIVE. A program that calls setsockopt with TCP_KEEPIDLE on macOS fails with this error, while the same program on Linux succeeds. Because the names differ across platforms, the portable approach is to test for each name at compile time or at run time and use whichever exists.

## Probing from the shell

On Linux, many of the tunables behind these options are also visible through sysctl, so a quick check confirms the kernel side before any code runs. The first command below shows the Linux default for the keepalive idle time, which is the value that TCP_KEEPIDLE overrides per socket.

```sh
# Linux: system-wide default for TCP keepalive idle time, in seconds
sysctl net.ipv4.tcp_keepalive_time
```

Probing from the shell does not prove that a particular option is accepted by the running binary, because the program may be linked against headers from a different release. A small test program that calls setsockopt for each candidate option gives a definitive answer on the target machine.

## Handling in code

In C, guard each option with a preprocessor test such as #ifdef TCP_KEEPIDLE and use the platform's alternative in the other branch. If the option is optional, ignore ENOPROTOOPT and record that the feature is absent. If the option is required, fail startup with the option name in the message, so the operator knows which setting was refused.

In Python, the socket module defines only the names the platform provides, so hasattr is a reliable guard. Checking for TCP_KEEPIDLE, then falling back to TCP_KEEPALIVE, covers the two common platforms. An OSError with this errno raised from setsockopt indicates that the guard was missing or that the kernel rejected the value.

## Keeping the fallback honest

A fallback that silently changes behaviour makes timeouts hard to reason about. When an option is skipped, log the substitution once at startup. Tests should cover the path where the option is absent, since that branch is the one most likely to rot.

## The level argument

Every option is identified by a level and a name. The level says which layer owns the option: SOL_SOCKET for generic socket options, IPPROTO_TCP for TCP options, and IPPROTO_IP for IPv4 options. Passing a valid name with the wrong level produces this error just as an unknown name does. When a setsockopt call fails, check the level before concluding that the kernel lacks the feature, because the mistake is more often a wrong constant than a gap in the system.

## Reading options back

getsockopt with the same level and name reads the current value. A program that sets an option and then reads it back can confirm that the kernel accepted it, and it can detect a silent substitution on systems that clamp values. Reading back is cheap and turns an assumption into a checked fact, which is worth doing for options that change timing behaviour.

## Documenting required options

A service that cannot run without a particular option should say so in its startup output, naming the option and the level. An operator facing this error from an unfamiliar kernel then has the constant name to search for, rather than a bare errno with no context.
