# v0.5 — Documentation and patch preview

Historical notes for the published v0.5 documentation and patch pre-release.

## Included
- Expanded device-specific Home integration and firmware mitigation documentation.
- Original project credits, reference manifests and lifecycle scripts.
- Recovered JavaScript patch and checksum-gated local patch helper.
- Proposed local packaging workflow and verification report.

## Limitations
- No prebuilt IPK is distributed. Third-party rights and bundled dependency notices require further review before binary publication.
- Exact upstream release provenance, full package build, and fresh installation remain unverified.
- Hardware observations apply to the LG 55NANO919PA with firmware 03.53.45 only. Reference script changes are not independently hardware-tested.
- Firmware mitigation is not a guarantee against updates; rollback has not been tested end-to-end.

Review the [README](README.md), [installation options](INSTALLATION-OPTIONS.md), [credits](CREDITS.md) and [verification report](TEST-RESULTS.md) before use. These notes describe v0.5, not the subsequent neutral edition.

## Outstanding review limitations

Original application: https://github.com/partridgeworks/webos-launcher . No modified IPK is supplied. No literal embedded PNG payload was found in the JavaScript; the data URI is constructed at runtime. The upstream third-party notice has been located; exact release correspondence remains unverified, and full SDK packaging has not been tested. This was a documentation and patch preview, not a fully validated release.

## Subsequent release

The experimental neutral IPK is available separately in [v0.5.1](https://github.com/TischoBerlin/webos-custom-launcher-standin/releases/tag/v0.5.1). The limitations above describe v0.5 and do not imply that v0.5.1 is hardware-tested.
