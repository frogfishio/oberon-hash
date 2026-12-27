# Limits

An array, a value and the total through `Update` may be of any size. The numbers here do not limit what a program can hash.

## fixed-by-the-standard
- Value: 65521, 4294967295, 256, 7
- Why: RFC 1950 fixes 65521 for Adler-32. A CRC-32 has 32 bits, so 4294967295 is the largest. RFC 1950 and RFC 1952 count in bytes of
  8 bits: 256 values, bits 0 to 7. With any other
  number the checksum is wrong, and no other program would accept the file.
- At the limit: `Resume` returns `FALSE` for a number that is larger, or for Adler-32 has a half of 65521 or more. No other input can
  reach these numbers.

## tables-of-crc32
- Value: 8
- Why: CRC-32 takes one byte for each table at a time. Measured with Oberon 1.2.0 for 1 MB: on an Apple computer about 140 MB a second with one table,
  350 with four and 410 with eight; on Intel 200 to 260 with one, the same with four, and 250 to 360 with eight. A table costs 2 KiB
  of memory.
- At the limit: nothing happens. The last one to seven bytes are taken one at a time, with the same result.
