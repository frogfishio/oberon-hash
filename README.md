# @oberon/hash

CRC-32 and Adler-32, the checksums of ZIP, gzip, PNG and zlib. For Oberon-07z, with no dependencies.

**They find accidents, not attacks.** Anyone can change data so that its checksum stays the same. To protect data, or to
name it by its content, use SHA-256, planned in `@oberon/crypto`. They are poor keys for a hash table too.

```oberon
MODULE Main;
(* The CRC-32 of a text, and that of a file read in pieces. *)
IMPORT CRC32 := Hash.CRC32, IO, IO.Console, IO.Files, Process, Text, Text.Fmt;

PROCEDURE SumFile(path: STRING; VAR sum: INTEGER): INTEGER;
VAR f: Files.File; s: CRC32.State; piece: ARRAY 65536 OF BYTE; n, status: INTEGER;
BEGIN
  status := Files.OpenRead(f, path);
  IF status = IO.Ok THEN
    REPEAT
      status := Files.ReadSome(f, piece, 0, LEN(piece), n);
      IF status = IO.Ok THEN ASSERT(CRC32.Update(s, piece, 0, n)) END
    UNTIL status # IO.Ok;
    ASSERT(Files.Close(f) = IO.Ok)
  END;
  IF status = IO.End THEN sum := CRC32.Value(s); status := IO.Ok END
RETURN status
END SumFile;

(* Always eight digits, with zeros in front. *)
PROCEDURE Digits(sum: INTEGER): STRING;
VAR style: Fmt.Style; text: STRING;
BEGIN
  Fmt.Default(style); style.width := 8; style.fill := "0";
  ASSERT(Fmt.Int(sum, 16, style, text) = Fmt.Ok)
RETURN text
END Digits;

PROCEDURE main(): INTEGER;
VAR path: STRING; sum: INTEGER;
BEGIN
  ASSERT(Console.PrintLine(Digits(CRC32.Of("123456789"::bytes))) = IO.Ok);
  IF Process.Argument(0, path) = Process.Ok THEN
    IF SumFile(path, sum) = IO.Ok THEN ASSERT(Console.PrintLine(Digits(sum)) = IO.Ok)
    ELSE ASSERT(Console.PrintLine("I cannot read that file.") = IO.Ok) END
  END
RETURN 0
END main;
END Main.
```

It prints `cbf43926`, and with the name of a file the CRC-32 of that file too.

## Getting started

The commands below use a Unix shell. Gritpack shows you the [Oberon](https://oberonlang.org) compiler licence and asks you to accept it.

```sh
curl -fsSL https://get.gritpack.org/install/gritpack | sh
export PATH="$HOME/.frogfish/gritpack/bin:$PATH"
gritpack install oberon
oberon new sum
cd sum
gritpack add @oberon/hash '=1.0.0'
gritpack add @oberon/stdlib '=1.0.0'
```

Then put the program above in `src/main.ob` and run it with `oberon run`, or with `oberon run -- FILE` for a file. The library itself does
not need the standard library; the example does, to read a file and to print.

The library works from Oberon 1.2.0 on. Reading `BYTES` is several times faster with 1.3.0, see [Speed](#speed).

## The calls

`Hash.CRC32` and `Hash.Adler32` have the same calls, for arrays of bytes. Each has a `State` type of its own, so they cannot be mixed up.

| Call | What it does |
| --- | --- |
| `Of(data)` | the checksum of a whole array |
| `Checksum(src, start, count, value)` | the checksum of a part of an array |
| `Update(s, src, start, count)` | add a part of an array to a state |
| `Value(s)` | the checksum of all bytes so far. You can go on afterwards. |
| `Reset(s)` | start again |
| `Resume(s, value)` | go on from a checksum that `Value` gave before |

A part of an array is `start`, the index of its first byte, and `count`, the number of its bytes, as in `Files.ReadSome`.

A fresh `State` is ready to use; `Reset` is only for the second time. A state is a plain value: a copy goes on by itself.

You can store a sum and go on later: keep the number that `Value` gives, and give it to `Resume` when more bytes come.

Values of type `BYTES` have a module of their own, `Hash.Managed`. `CRC32.Of` takes an array only and does not compile with `BYTES`.

| Call | What it does |
| --- | --- |
| `CRC32(data)`, `Adler32(data)` | the checksum of the value |
| `UpdateCRC32(s, data)`, `UpdateAdler32(s, data)` | add it to a state of `Hash.CRC32` or `Hash.Adler32` |

For a text take its UTF-8 bytes: `Managed.CRC32(Text.Encode(name))`, or `CRC32.Of("name"::bytes)` for a constant.

## When a call says FALSE

`Checksum` and `Update` return `FALSE` if the part is not inside the array: `start` or `count` is negative, or
`start + count` is beyond the end. Then nothing has changed, neither the state nor `value`. That is the only way they
can fail, so if you know that the part is right, an `ASSERT` is enough. An empty part is right anywhere up to the end.

`Resume` returns `FALSE` if the number cannot be such a checksum: for CRC-32 if it is not from 0 to 4294967295, for Adler-32 if one of its
halves is 65521 or more. The state has not changed then.

## The value

A checksum is an INTEGER from 0 to 4294967295. Formats write it as four bytes, and not all in the same order:

| Format | Checksum | Order | From `Binary` in the standard library |
| --- | --- | --- | --- |
| ZIP, gzip | CRC-32 | lowest byte first | `WriteU32LE` |
| PNG | CRC-32 | highest byte first | `WriteU32BE` |
| zlib | Adler-32 | highest byte first | `WriteU32BE` |

**How do I get eight digits?** Checksums are usually written with eight hexadecimal digits. `Text.FromIntBase(sum, 16)` leaves out the
zeros in front, so `0a6216d9` becomes `a6216d9`. `Digits` in the example above keeps them.

Other sums go by the name of CRC-32 as well. This is the one with the polynomial `EDB88320`, also known as
CRC-32/ISO-HDLC. It is not CRC-32C, and not what the command `cksum` prints without options.

## Limits

- One array holds what the program gives it. Through `Update` there is no limit on the total.
- `Hash.CRC32` and `Hash.Adler32` allocate nothing and work with `--heap none`. `Hash.Managed` does not, as `BYTES` need a heap.
- `Hash.CRC32` keeps 8 tables of 256 numbers, 16 KiB of memory filled once at the start. The program file grows by less than 1 KB.
- Two states can be used from two threads. One state must not be.
- [LIMITS.md](LIMITS.md) names every number in the code that could be a limit, and why it has its value.

## Speed

Megabytes in a second, for a value of 1 MB:

| | From an array | From `BYTES`, Oberon 1.3.0 | From `BYTES`, Oberon 1.2.0 |
| --- | --- | --- | --- |
| CRC-32, Apple M1, macOS | 460 to 710 | 630 to 660 | 85 to 105 |
| CRC-32, Intel Core i9-9980HK, Linux | 190 to 350 | 500 to 610 | 55 to 75 |
| Adler-32, Apple M1, macOS | 285 to 300 | 250 to 265 | 40 to 60 |
| Adler-32, Intel Core i9-9980HK, Linux | 170 to 210 | 140 to 325 | 35 to 50 |

Measured with `-O`, while other programs used both machines too. Arrays are as fast with 1.2.0 as with 1.3.0. 100 bytes take less than a
microsecond with 1.3.0.

## What was checked

- 300 files of seeded bytes, 29 MB, against two programs on macOS: `cksum -o 3` for CRC-32 and the zlib inside Git for
  Adler-32. Every sum was the same. The answers for six other files are stored in `tests/oracle/src/Cases.ob`.
- A second implementation, written from the definitions, on 1000 inputs from a seed in each run.
- Every division of `123456789` into pieces, wrong ranges, copies of a state, and the values where a sum passes zero.

The published check values, the sums of the nine characters `123456789`:

| CRC-32 | Adler-32 |
| --- | --- |
| `CBF43926` | `091E01DE` |

The tests were run on macOS arm64 and Linux x86-64, with Oberon 1.2.0 and, on Linux, 1.3.0 too.

## Running the tests

```sh
git clone https://github.com/frogfishio/oberon-hash.git
cd oberon-hash
gritpack sync
oberon run --member tests
oberon run --member tests/oracle
```

Exit status 0 means that every test passed. A failure names the line that failed.

## Licence

MIT, see [LICENSE](LICENSE).
