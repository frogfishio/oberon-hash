# Limits

## crc-byte-bits

- Value: 7
- Why: The bitwise CRC-32 processes each 8-bit byte once, from its least significant bit to its most significant bit. Zero-based iteration therefore ends at bit 7. This follows the CRC-32 procedure described in [RFC 1952, appendix 8](https://www.rfc-editor.org/rfc/rfc1952#section-8).
- At the limit: Every input byte contributes exactly eight bit steps. The caller chooses the input length and may continue the same state across calls.

## adler-modulus

- Value: 65521
- Why: [RFC 1950, section 2.2](https://www.rfc-editor.org/rfc/rfc1950#section-2.2) defines Adler-32's two running sums modulo this prime. Using another modulus gives a different checksum from interoperating zlib implementations.
- At the limit: Each sum is reduced after each input byte. Since the previous sums are below the modulus and an input byte is at most 255, a single subtraction suffices for each update; callers can continue without a package-fixed input length.
