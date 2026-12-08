# Installation options — experimental preview

**Neither new packaging route has been tested on a TV.** Do not enable native Home integration until the launcher and manual WAM launch work.

## A. Neutral edition

The experimental neutral IPK is available from [v0.5.1](https://github.com/TischoBerlin/webos-custom-launcher-standin/releases/tag/v0.5.1). SHA-256: `a5fb06acdf3dc88df83a73de775bb3e3a9f740dcaf5dcc7a8d874694d33e0d7f`. [Download the IPK](https://github.com/TischoBerlin/webos-custom-launcher-standin/releases/download/v0.5.1/com.webosbrew.launcher-test_1.0.0_all-neutral-UNTESTED.ipk). Verify its checksum, install with [webOS Dev Manager](https://github.com/webosbrew/dev-manager-desktop), and test apps, inputs and clock before following README section 2 for manual WAM validation. This IPK uses neutral placeholder icons and has not been tested on hardware. Option B retains the original graphics for local use.

## B. Local build (Linux or WSL)

Requirements: Python 3, GNU patch, ar, tar, the webOS CLI (ares-package), and a local copy of this repository. Obtain the original IPK from [upstream releases](https://github.com/partridgeworks/webos-launcher/releases). The precise upstream release has not yet been identified; the script rejects incompatible JavaScript bytes.

Work on your computer, not on the TV. Inspect the archive before extraction; use only a trusted upstream package. In a terminal at the repository root, substitute the actual absolute IPK path:

```sh
IPK=/absolute/path/to/original.ipk
WORK=$(mktemp -d)
ar p "$IPK" data.tar.gz > "$WORK/data.tar.gz"
tar -tzf "$WORK/data.tar.gz"
```

After reviewing the archive paths, extract into the temporary directory:

```sh
mkdir "$WORK/extracted"
tar -xzf "$WORK/data.tar.gz" -C "$WORK/extracted"
APP="$WORK/extracted/usr/palm/applications/works.partridge.webos-launcher"
python3 scripts/apply-launcher-patch.py "$APP"
```

Stop if any command fails. The script checks the original and resulting JavaScript SHA-256 before replacing the local file. Do not bypass these checks.

```sh
cp config/appinfo.json "$APP/appinfo.json"
mkdir "$WORK/output"
ares-package -o "$WORK/output" "$APP"
```

Retain all original assets and license notices in the local copy. Do not redistribute third-party assets without permission. Install the resulting IPK using [webOS Dev Manager](https://github.com/webosbrew/dev-manager-desktop). Test the standalone launcher first, then follow README for manual WAM validation, boot hooks and recovery.

The JavaScript checksums have been verified against the recovered patch. The full packaging workflow and installation of a newly built IPK remain untested. Do not treat this as a verified reproducible release.

## Obtaining the original application

Use the [original project releases](https://github.com/partridgeworks/webos-launcher/releases) as the starting point. The exact compatible release is not independently established; the input SHA-256 check in the patch script is mandatory. Full SDK packaging has not been verified. The prebuilt neutral IPK is available under option A; no original-graphics IPK is distributed.
