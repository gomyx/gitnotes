# EILSEQ: Illegal byte sequence

EILSEQ is the errno value a conversion routine or file system sets when it reads bytes that do not form a valid character in the encoding it was told to expect.

The number is 92 on macOS and 84 on Linux, so compare against the symbolic name in code and never against a literal.

## Which calls report it

The C multibyte and wide-character family is the most common source. `mbrtowc(3)` and `wcrtomb(3)` return `(size_t)-1` and set EILSEQ when a sequence is malformed for the current locale. `iconv(3)` does the same when its input contains a byte that cannot be converted, and it also sets EINVAL when the input ends in the middle of a character, which is a different condition and needs a different response.

File systems can produce EILSEQ too. Some file systems refuse names that are not valid UTF-8, and a create or rename of such a name fails with this value. Behavior varies by file system and by mount options, so the error is best treated as a property of the name you passed rather than of the disk.

## Typical causes

Most reports trace back to one of four situations:

- A file encoded as Latin-1, Windows-1252, or Shift_JIS was read as if it were UTF-8, or the reverse.
- The process runs under the C locale, so a multibyte function treats every byte above 127 as invalid.
- A buffer was cut in the middle of a multibyte character, typically by a fixed-size read or by a `strncpy` that counted bytes instead of characters.
- A file name came from another operating system and carries bytes that the local file system will not accept.

The first two account for most cases in practice. A quick way to tell them apart is to print the offending bytes in hexadecimal and compare them with the locale in effect (`locale` in a shell).

## Handling it in C

Check the return value of every conversion call, then branch on errno. The example below converts a buffer with `iconv` and reports where the bad input begins.

```c
#include <errno.h>
#include <iconv.h>
#include <stdio.h>

int convert(iconv_t cd, char *in, size_t inlen, char *out, size_t outlen) {
    char *ip = in, *op = out;
    size_t il = inlen, ol = outlen;
    if (iconv(cd, &ip, &il, &op, &ol) == (size_t)-1) {
        if (errno == EILSEQ) {
            fprintf(stderr, "invalid input at byte %zu\n", (size_t)(ip - in));
            return -1;
        }
        if (errno == EINVAL) {
            fprintf(stderr, "truncated input\n");
            return -1;
        }
        if (errno == E2BIG) {
            return 1;  /* output buffer full: caller should grow it */
        }
        return -1;
    }
    return 0;
}
```

Use `//IGNORE` or `//TRANSLIT` suffixes on the target encoding only when silent data loss is acceptable, because they hide the error you are trying to find.

## Handling it in Python

Python normally raises `UnicodeDecodeError` for bad text, not `OSError`, so catch that first. EILSEQ reaches Python as an `OSError` with `e.errno == errno.EILSEQ` only when an OS call such as `os.rename` or `os.open` fails. Pass `errors="surrogateescape"` to `os.fsdecode` or `open` when you need to carry such bytes through without losing them. The `errno` module exposes `EILSEQ` on both platforms, so `errno.EILSEQ` is safe to reference directly.

## Mistakes to avoid

Retrying does not help. EILSEQ describes the input, and the same bytes will fail again. Ignoring the return value of `iconv` or `mbrtowc` is the other frequent error, because the output buffer then holds partial text that looks valid. Finally, do not read errno after a call that succeeded; its value is only meaningful when the call reported failure.
