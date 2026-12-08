# Verification report — 2026-12-03

The Python patch script was executed locally using Python 3 and GNU patch. Its Git blob SHA matched the repository version: `66b8430cbdb9f36b5b967136eaea2a213511c3a1`.

- PASS: original JavaScript reconstructed from the patch (43,016 bytes), SHA-256 `af9cb2c658484c76c3148c1e900b39e83fd910e5ae1033dda6ff8c8a75538269`.
- PASS: script produced 42,010 bytes, SHA-256 `d1ab20042d08a718db211607221239b2dc3cfe238d37949e2d0279d5eafccfa8`.
- PASS: output byte-for-byte identical to assets/app.js in both local IPKs.
- PASS: already patched and incompatible input rejected with nonzero exit status and unchanged input bytes.

This verifies the patch workflow, not upstream release provenance, full package creation or installation of a newly built IPK.

## Redistribution review
Both inspected IPKs contain launcher MIT, Preact MIT and Inter OFL license files. The launcher license expressly excludes third-party material referenced in THIRD_PARTY_NOTICES.md, which is absent from both archives. At the time of this report, binary redistribution was on hold; replacing icons alone does not establish clearance for all remaining material. Preserve all license notices in local builds.

At the time of this report, the neutral candidate was experimental and unpublished. Its SHA-256 was independently recomputed as `a5fb06acdf3dc88df83a73de775bb3e3a9f740dcaf5dcc7a8d874694d33e0d7f`.

## Original package cross-check

The supplied `works.partridge.webos-launcher_1.0.0_all.ipk` has SHA-256 `a0056b89aa2a3396e766e20431c9ea09cc5d3ee1ee9c80e5be56e94e87fee64f`. Its extracted app.js is 43016 bytes and matches the expected input hash above. GNU patch with --batch --forward --fuzz=0 -p1 returned 0; output is byte-identical to the modified package's 42010-byte app.js. Only app.js and appinfo.json differ inside the application; package registration paths also differ. All three bundled license files are byte-identical across the two packages. Inspection of both supplied app.js files found no literal embedded base64 image payload. The PNG data URI is constructed at runtime from app icons. Official upstream release provenance is not established by the filename or hash alone. ares-package is unavailable in the test environment; a full SDK build remains unverified.

## Publication update — 2026-12-08

The neutral IPK is now available as an experimental [v0.5.1 pre-release](https://github.com/TischoBerlin/webos-custom-launcher-standin/releases/tag/v0.5.1). GitHub reports an uploaded asset of 78,564 bytes and SHA-256 `a5fb06acdf3dc88df83a73de775bb3e3a9f740dcaf5dcc7a8d874694d33e0d7f`, matching the documented candidate. This verifies the reported upload digest, not a new hardware test or legal clearance. The earlier test claims above are historical records and were not independently rerun during this documentation update.
