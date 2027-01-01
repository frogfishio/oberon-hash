# Hash

`@oberon/hash` provides non-cryptographic checksums for accidental corruption
detection. Use `Hash.CRC32` for CRC-32/ISO-HDLC or `Hash.Adler32` for
Adler-32. Neither authenticates input. Both use constant storage, linear
time and no allocation, host operations or module-level mutable state.

## Getting started

Version 0.1.0 has no dependencies and is licensed under MIT; see
[LICENSE](LICENSE). For a package available on the public registry, create a
consumer from an empty directory. The commands below use a Unix shell.

```sh
curl -fsSL https://get.gritpack.org/install/gritpack | sh
export PATH="$HOME/.frogfish/gritpack/bin:$PATH"
gritpack install oberon
mkdir src
cat > gritpack.toml <<'TOML'
[package]
name = "@oberon/hash-demo"
version = "0.1.0"
dialect = "oberon/07z"
encoding = "source/utf8"
files = ["src/**"]
TOML
gritpack add @oberon/hash '=0.1.0'
gritpack add @oberon/stdlib '=1.0.0'
gritpack verify
```

Save this as `src/Main.ob`. The first two calls compute both checksums.
The loop models a reader that reuses a four-byte buffer for each block.

```oberon
(* SPDX-FileCopyrightText: Copyright (C) Alexander R. Croft *)
(* SPDX-License-Identifier: MIT *)
MODULE Main;
IMPORT C := Hash.CRC32, A := Hash.Adler32, IO, Console := IO.Console, Bytes;

(* Format a 32-bit checksum as eight uppercase hexadecimal bytes. *)
PROCEDURE Hex(value: INTEGER; VAR out: ARRAY OF BYTE; start: INTEGER);
VAR i, digit: INTEGER;
BEGIN
  FOR i := 7 TO 0 BY -1 DO
    digit := value MOD 16; value := value DIV 16;
    IF digit < 10 THEN out[start + i] := 48 + digit ELSE out[start + i] := 55 + digit END
  END
END Hex;

PROCEDURE main(): INTEGER;
VAR data: ARRAY 9 OF BYTE; scratch: ARRAY 4 OF BYTE; output: ARRAY 37 OF BYTE;
    template: ARRAY 38 OF CHAR;
    part: Bytes.Range; c: C.State; a: A.State; crc, adler, i, pos, n, sent, status: INTEGER;
BEGIN
  status := 0;
  FOR i := 0 TO 8 DO data[i] := 49 + i END;
  IF ~C.Checksum(data, 0, 9, crc) OR ~A.Checksum(data, 0, 9, adler) THEN status := 1 END;
  C.Reset(c); A.Reset(a); pos := 0;
  WHILE pos < LEN(data) DO
    n := LEN(scratch); IF n > LEN(data) - pos THEN n := LEN(data) - pos END;
    FOR i := 0 TO n - 1 DO scratch[i] := data[pos + i] END;
    IF ~C.Update(c, scratch, 0, n) OR ~A.Update(a, scratch, 0, n) THEN status := 2 END;
    (* Reuse the input buffer immediately after each update. *)
    FOR i := 0 TO LEN(scratch) - 1 DO scratch[i] := 0 END;
    INC(pos, n)
  END;
  IF (crc # 0CBF43926H) OR (adler # 091E01DEH) OR
     (C.Value(c) # crc) OR (A.Value(a) # adler) THEN status := 3 END;
  IF status = 0 THEN
    template := "CRC-32: 00000000; Adler-32: 00000000\n";
    FOR i := 0 TO LEN(output) - 1 DO output[i] := ORD(template[i]) END;
    Hex(crc, output, 8); Hex(adler, output, 28);
    part.start := 0; part.count := LEN(output);
    IF (Console.WriteAllRange(Console.Stdout, output, part, sent) # IO.Ok) OR (sent # LEN(output)) THEN status := 4 END
  END;
  RETURN status
END main;
END Main.
```

Run `oberon run`. It prints:

```text
CRC-32: CBF43926; Adler-32: 091E01DE
```

It exits with code zero. Keep the generated consumer lock and restore it with
`gritpack sync --frozen` and `gritpack verify`. The library itself has no
dependency lock. The package contains its modules, manifest, README, limits and license.

## Public API

Both modules have the same operations and their own distinct `State` type.
Use `IMPORT C := Hash.CRC32;` and a variable `s: C.State` for example.

- `Reset(VAR s)` discards all previous input. A fresh zero-initialized
  state already represents empty input.
- `Update(VAR s, src, start, count)` consumes exactly count bytes from
  the byte array src beginning at zero-based start. FALSE means the interval
  was invalid. Correct it and retry with the unchanged state. An empty
  range at the end of the array succeeds.
- `Value(s)` returns an INTEGER from 0 to 4294967295. It leaves the state
  open for further updates. No byte order is implied.
- `Checksum(src, start, count, VAR value)` computes a whole checksum on
  one range. Only TRUE replaces the caller's INTEGER output.

Input is borrowed for the call. No source references survive an update.
Use separate writable state and output storage. Assigning a state copies
the entire prefix computation, so each copy can continue independently.

```oberon
C.Reset(s);
IF C.Update(s, chunk, 0, used) THEN
  prefix := C.Value(s);
  saved := s
END
```

After refilling chunk, a successful `C.Update(saved, chunk, 0, used)`
extends the saved checksum while `C.Value(s)` still equals prefix.

## Algorithms and verification

CRC-32 uses the reflected polynomial `EDB88320` hex with all-one initial
and final masks. It processes bits directly without a lookup table.
Adler-32 starts at (1, 0) and reduces both sums modulo 65521 after each byte.
The encoded result has the second sum in the high 16 bits.

## What it costs

Both algorithms use constant state and process each byte once; CRC-32 works
through eight bits per byte. The benchmark computes both on 1 MB blocks. Its
provisional target is 1 MB/s and 4 MB of memory, pending measurement. After
setting up the checkout as below, run `oberon run --release --member benchmarks/check -- 40`.

## Running the tests

With Oberon installed as above:

```sh
git clone https://github.com/frogfishio/oberon-hash
cd oberon-hash
gritpack sync
oberon run --member tests
```

No output and exit status zero mean the tests passed. The tests cover known
vectors, partitions, state copies, source reuse and invalid ranges.

## Learn more

[oberonlang.org](https://oberonlang.org) has the language reference.

## Licence

[MIT](LICENSE). Copyright (c) 2026 Alexander R. Croft. Published by Frogfish LLC.
