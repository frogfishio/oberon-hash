# Hash · streaming checksums and interoperable bytes

Phase 7 · @oberon/hash already implements Hash.CRC32 and Hash.Adler32 in `src/Hash`. Both have distinct concrete State records and no runtime or host dependency. These checks detect accidental corruption only. Never use them for authentication, signatures, secret comparisons or untrusted hash-table collision resistance.

## Current client

```oberon
IMPORT C := Hash.CRC32;
VAR state, saved: C.State; data: ARRAY 9 OF BYTE; i, value: INTEGER;
BEGIN
  FOR i := 0 TO 8 DO data[i] := 49 + i END;
  ASSERT(C.Update(state, data, 0, 4));
  saved := state;
  ASSERT(C.Update(state, data, 4, 5));
  ASSERT(C.Value(state) = 0CBF43926H);
  ASSERT(C.Checksum(data, 0, 4, value));
  ASSERT(C.Value(saved) = value)
```

Reset restores the empty checksum. A zero-initialized state is also valid. Update borrows its input for the call. A state copy continues independently after source reuse. Invalid intervals return FALSE without altering state or the prior Checksum output. Value is a nonnegative INTEGER through 4294967295.

## Proposed typed additions

```oberon
PROCEDURE WriteLE*(s: State; VAR dst: ARRAY OF BYTE; start: INTEGER): BOOLEAN;
PROCEDURE WriteBE*(s: State; VAR dst: ARRAY OF BYTE; start: INTEGER): BOOLEAN;
```

- [ ] Coordinate a wire-format client first. gzip and ZIP need CRC-32 in little-endian order. zlib needs Adler-32 in big-endian order. Prefer composing existing Binary U32 operations if the package dependency and byte order permit it. Otherwise add the two checked serializers to a separate wire adapter. Require four writable bytes and preserve all bytes on refusal.
- [ ] Keep the existing direct polynomial implementation as a reference. Benchmark a bounded lookup table in a separate candidate on short, 4 KiB and 1 MiB inputs. Record instruction and storage costs. Retain state copy semantics, checked INTEGER behavior and heap-free execution.
- [ ] Add a named CRC32C variant only for a demonstrated consumer. Use a distinct module and State so a CRC-32 prefix cannot accidentally continue as CRC32C. Keep suitability and polynomial identity explicit.

## Acceptance

- [x] Verify the existing client, expanded checks, runner parity and isolated installation on published build 371. See [qualification](QUALIFICATION.md).
- [x] Use the approved published build 371 as the downstream baseline; one compiler suffices.
- [x] Apply the approved MIT license.
- [x] Coordinate the shared runner switch and archive the previous tests/check.py after selection and failure checks.
- [x] Repack and verify clean installation and frozen restore of the licensed candidate using a local fixture.
- [ ] For the proposed wire helpers expect CRC bytes 26 39 F4 CB and Adler bytes 09 1E 01 DE at offset one with both guard bytes intact. A three-byte destination and maximum INTEGER start must fail atomically. Compare independent Python zlib results on all byte values and irregular repeated chunks.
