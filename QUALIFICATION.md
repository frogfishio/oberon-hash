# Hash 0.1.0 · distribution qualification

For the current capsule, lock and installation results, see [installation documentation review](#installation-documentation-review).

The owner accepted the checksum implementation and local Bosun pattern. MIT
is approved and the published Oberon 1.0.0+build-371 compiler is the approved
downstream baseline. One published compiler suffices. Publication requires
separate authorization.

The complete [pre-license qualification](evidence/archive/qualification-pre-license.md),
its [input inventory](evidence/inputs.sha256), and supporting evidence are
preserved as historical records. The pre-license capsule SHA-256 was
`923ecb1749f8d70cefc3c41bef8ffb7756452d8a8a0e9e299a9161f66309ca42`.
That digest and the historical installation results do not identify the
licensed candidate. The inventory describes the earlier candidate and should
not be interpreted as an inventory of this changed tree.

The source, public client and profile definitions are unchanged in this
documentation and packaging step, so their historical algorithm and mutation
evidence remains relevant subject to integration review. The licensed package was repacked and tested by clean install, frozen restore
and external example execution as recorded below. Local staged installation
is not a public release.

The license text and copyright notice follow the first-party stdlib license.
No third-party license or copyright notices were found in the current package
source or documentation; the archived qualification records the independent
reference checks. This is a source notice review, not a provenance audit.

Authorship and independent verification are recorded below.

## Assignment 002 integration evidence

Astra independently ran the shared selection tests (three passed), Bosun
discovery and pack, and the shared Hash test in plain, optimized and heap-free
profiles. The historical CRC polynomial mutation produced client exit 41 and
propagated failure to the shared caller; the restored run passed. Logs and
gate records are retained in [assignment 002 evidence](evidence/assignment-002/).
The archived original runner remains at [check.py](evidence/archive/check.py);
its active package entry point was removed after those checks. Historical
algorithm and mutation matrix results remain in the pre-license qualification.

The historical pre-documentation-review licensed capsule recorded by Astra had SHA-256
`e647575e0471a576ec33b29e75391ac187b8b7ea2dcde069ad93384d64293edd`.
Astra ran clean install and cold frozen restore against a read-only local
fixture after correcting its TLS leaf certificate. The initial failed TLS
probe is retained as `hash.install`; the successful `hash2.install` and
`hash2.restore` logs and gate records are retained beside it. Install passed
19 steps; restore passed 16. Each fetched the capsule once. All five installed
files and both locks matched, and both copies of the README example passed.
The executable SHA-256 was
`8e205a5078461bd3a725547667c956f35fe753ac08a00c4367a4ad6cde62be64`;
the [historical consumer lock](evidence/assignment-002/pre-readme-review/consumer.lock) SHA-256 was
`f7524d49e18ae73fd9a9aadaf27195ab93d547e35c51a7bdc4fb4641b1cd49cc`.
The fixture endpoint was temporary; these observations do not establish public
registry availability. [Tools](evidence/assignment-002/tools.log) and the
[current input inventory](evidence/assignment-002/inputs.sha256) are retained
separately from the pilot inventory. The current inventory covers source,
tests, examples, Bosun, manifest, README and license; evidence and this
qualification record are excluded. For the optional local reviewer fixture, after `bosun check`, run these
as separate gated units with the same absolute scratch and compiler paths:

```sh
node ../oberon-ecosystem/stage-fixture.mjs install ABS_SCRATCH ABS_COMPILER
node ../oberon-ecosystem/stage-fixture.mjs restore ABS_SCRATCH ABS_COMPILER
```

Terra A authored package distribution documents, manifest and Bosun staging;
Terra B authored shared runner integration and selection tests. Astra reviewed
and ran the integration checks above. Astra independently verified the fixture install and restore.

Astra also replayed Bosun clean, CRC, Adler, refusal and restored cases in
each of debug, optimized and heap-free profiles. Clean and restored cases
passed; the respective planted defects reached exits 41, 42 and 43 in all
three profiles. The logs and gate JSON are in assignment-002 evidence.

## Installation documentation review

The consumer command now quotes the exact version constraint for Bash and zsh
and separates public-registry and local-hub instructions. Astra verified both
shells receive the same literal argument; the original zsh failure is retained.
Only README prose changed, so earlier implementation and mutation evidence
remains applicable. The former [qualification and inputs](evidence/assignment-002/pre-readme-review/)
remain archived.

Astra repacked and installed the local capsule SHA-256 `6ffb7f406591ad5b93842cd87f6ba22628d53a7d9081243e637834e730189769`, then
restored the same [consumer lock](evidence/assignment-002/consumer.lock) with
SHA-256 `3601c07ab47277cd7007e00f59cb182d50da956976a1fb34b07aab220dcc7ba2` in a fresh cache. Install passed 19 steps, restore 16,
with one capsule GET per run; installed files and executable matched. Both
current example executables have SHA-256 `8e205a5078461bd3a725547667c956f35fe753ac08a00c4367a4ad6cde62be64`. Review
logs, gate JSON and the refreshed [input inventory](evidence/assignment-002/inputs.sha256)
are retained. Local fixture results do not establish public availability.

## Pattern disposition

Reuses [pattern 1, live prefix](../oberon-ecosystem/patterns/bytes.md#1-live-prefix): the [public consumer](examples/Main.ob) overwrites its four-byte scratch after each update and compares streaming with one-shot checksums. The [client](tests/src/Main.ob) tests source reuse and independent state copies. The zero-state representations remain checksum-specific: CRC stores the complemented remainder, yielding checksum zero, while Adler stores `a-1` and `b`, yielding empty checksum one.

Terra authored this disposition. Astra reviewed the caller and independently replayed the heap-free client; see the retained `review.hash.replay` log and gate record.
