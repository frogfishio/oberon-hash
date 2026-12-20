# Hash

`@oberon/hash` provides non-cryptographic checksums for accidental corruption
detection. Use `Hash.CRC32` for CRC-32/ISO-HDLC or `Hash.Adler32` for
Adler-32. Neither authenticates input. Both use constant storage, linear
time and no allocation, host operations or module-level mutable state.

## Consumer example

Version 0.1.0 has no dependencies and is licensed under MIT; see
[LICENSE](LICENSE). For a package available on the public registry, create a
consumer from an empty directory on Linux x86-64.

```sh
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
gritpack verify
```

Save this as `src/Main.ob`. The first two calls compute both checksums.
The loop models a reader that reuses a four-byte buffer for each block.

```oberon
MODULE Main;
IMPORT C := Hash.CRC32, A := Hash.Adler32;

PROCEDURE main(): INTEGER;
VAR data: ARRAY 9 OF BYTE; scratch: ARRAY 4 OF BYTE;
    c: C.State; a: A.State; crc, adler, i, pos, n, status: INTEGER;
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
  RETURN status
END main;
END Main.
```

Run `oberon build . -O --heap none -o demo` then `./demo`. Success is silent
with exit code zero. Keep the generated consumer lock and restore it with
`gritpack sync --frozen` and `gritpack verify`. The library itself has no
dependency lock. The capsule contains its modules, manifest, README and license.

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

### Checking a source checkout

Use Bosun 0.1.9+build-650 (Captain tasks), Gritpack 1.2.91+build-1356,
Linux coreutils, grep, awk, sed and Oberon 1.0.0+build-371. The compiler
SHA-256 is `1ad0fb64d32d69ad56d1055f87935aae6462aa99c4d7b04912b751e0f1f65c1f`.
Use a fresh, existing absolute scratch directory for every invocation.
Run one command per resource-gate unit on Victus.

```sh
bosun list --json
bosun check
bosun test compiler="$(command -v oberon)" scratch="$(mktemp -d)" profile=debug
bosun mutate compiler="$(command -v oberon)" scratch="$(mktemp -d)" profile=debug fault=crc
```

Check packs the manifest and sources. Test builds a disposable two-member
workspace. Repeat with `profile=optimized` (-O) and `profile=heap-free`
(-O --heap none). Mutate deliberately fails the task. Require the final
client step to exit 41 for `crc` (digits), 42 for `adler` (FF) or 43 for
`bad` (output on refusal), between passing test runs. A build error proves
nothing. Inspect the report under .bosun and remove each scratch directory
after collecting evidence. Tools need local execution, project read access
and writable .bosun, temporary and scratch storage. No registry is needed
for these tasks. The historical Python runner and evidence remain archived.

Known vectors were cross-checked
with Python zlib. Cases include every partition of ASCII `123456789`,
all byte values, repeated bytes, state copies, source reuse and invalid
intervals with extreme INTEGER values.

| Bytes | CRC-32 hex | Adler-32 hex |
|---|---|---|
| Empty | 00000000 | 00000001 |
| ASCII 123456789 | CBF43926 | 091E01DE |
| 0 through 255 | 29058C73 | ADF67F81 |
| 8192 copies of 255 | B4293435 | F4A3E1D2 |

### Local staged hub

For a separately prepared local hub, append `--hub "$hub" --ca "$ca"` to
both `gritpack add` and `gritpack sync --frozen`. Set `hub` to the local hub
address and `ca` to its CA file. These local checks do not establish public
registry availability.

### Staged installation check

With a read-only loopback hub already serving the candidate capsule and a CA
file, run `bosun check` first to create `.bosun/hash.capsule`. Use an existing
fresh absolute scratch directory, an absolute compiler path,
an absolute CA path, and `hub=127.0.0.1:PORT`. Set `path` to a PATH containing
Gritpack and required system tools. Run these as separate gate units, using
the same arguments and scratch directory for both:

```sh
bosun install compiler="$compiler" scratch="$scratch" hub="$hub" ca="$ca" path="$PATH"
bosun restore compiler="$compiler" scratch="$scratch" hub="$hub" ca="$ca" path="$PATH"
```

The first task creates a consumer, installs and checks the README example;
the second copies its lock into a separate fresh consumer, restores with
empty caches and repeats it. A restore cannot reuse the same scratch directory
a second time.
Both compare the capsule digest with the lock and installed files with this
checkout. These tasks require a separately prepared hub and do not publish.
