# webOS Custom Home & Firmware Shield - Standin to avoid original launcher


> [!WARNING]
> ## USE AT YOUR OWN RISK – NO WARRANTY
>
> This project involves advanced modifications to rooted LG webOS TVs.
>
> **This setup has only been tested on the following device:**
>
> - **TV model:** LG 55NANO919PA (2021)
> - **Firmware:** 03.53.45
> - **webOS SDK:** 6.5.3
> - **Hardware platform:** LM21U_DVB_EU
>
> Incorrect execution may result in boot loops, loss of functionality, loss of root access, data loss or a permanently unusable device (bricking).
>
> - Use this guide entirely at your own risk.
> - No warranty or guarantee is provided.
> - Compatibility with other TV models or firmware versions is not guaranteed.
> - Modifications may affect your manufacturer's warranty.
> - Firmware update blocking is not guaranteed to be 100% effective.
> - Always create backups before making any changes.
>
> The authors and contributors accept no responsibility for damage or data loss, to the extent permitted by applicable law.


## Original project, credits & license

**Heartfelt thanks to the [webos-launcher contributors](https://github.com/partridgeworks/webos-launcher). Their launcher work was my baseline for using as standin.** Please visit and support the original project. This independent Home integration is not an official upstream release.

![Custom Home Launcher preview](launcher-preview.png)

*Custom Home Launcher running on the LG 55NANO919PA — AI-enhanced photograph for illustration, not an unaltered screenshot.*



**The main goal of this project is to integrate an existing custom launcher as a stand-in for LG Home, independently of the launcher itself. I wanted to share my experience after weeks of fighting and hundreds of prompts :o) This would not have been possible without the excellent documentation from the [webOS Homebrew community](https://github.com/webosbrew) and [CleanYourTV](https://github.com/lasharor/cleanyourtv-WebOS). Other custom launchers may work too, but have not been tested; this launcher was my personal preference.** 




The recovered launcher carries an MIT license (Copyright (c) 2026 webos-launcher contributors), with third-party assets excluded. See [credits](CREDITS.md). The experimental neutral IPK is available; original third-party graphics are not redistributed in that package.

Community field notes from a rooted LG webOS television, December 2026. Revision 0.5.1 — experimental neutral IPK and local patch preview.

## Installation choices

Two experimental installation routes are available. Neither new packaging route has been tested on a TV.

| | Option A — Prebuilt neutral IPK | Option B — Local build |
| --- | --- | --- |
| Availability | **[Download IPK](https://github.com/TischoBerlin/webos-custom-launcher-standin/releases/download/v0.5.1/com.webosbrew.launcher-test_1.0.0_all-neutral-UNTESTED.ipk) — untested** | **Available as experimental instructions** |
| Method | Install a prepared IPK using webOS Dev Manager | Patch and package the original launcher on your computer |
| Requirements | Rooted TV and webOS Dev Manager | Rooted TV, original compatible IPK, Linux or WSL, Python 3, GNU patch, ar, tar and webOS CLI |
| Validation | Experimental candidate; not hardware-tested | Full packaging and installation not yet hardware-tested |

**Visual differences:** Option A uses neutral placeholder icons instead of the original app logos and input graphics. Option B retains the original graphical assets from the user's compatible upstream package for local use. The launcher preview photograph above illustrates the configuration with original graphics, not the Neutral Edition. Neither option comes with a guarantee of functionality.

### Option A — Prebuilt neutral IPK (experimental, untested)

[Download the neutral IPK](https://github.com/TischoBerlin/webos-custom-launcher-standin/releases/download/v0.5.1/com.webosbrew.launcher-test_1.0.0_all-neutral-UNTESTED.ipk) from [v0.5.1](https://github.com/TischoBerlin/webos-custom-launcher-standin/releases/tag/v0.5.1). Verify SHA-256 against the release notes, install using webOS Dev Manager and test standalone operation before proceeding to section 2. See [installation instructions](INSTALLATION-OPTIONS.md). This package has not been tested on hardware.

### Option B — Build your own IPK (experimental)

Follow the [step-by-step local build instructions](INSTALLATION-OPTIONS.md). Obtain the original launcher from upstream, apply the [checksum-gated patch](patches/launcher.patch) using the [patch script](scripts/apply-launcher-patch.py), package it locally and install it using [webOS Dev Manager](https://github.com/webosbrew/dev-manager-desktop). The exact compatible upstream build remains unidentified; never bypass the checksum checks. See the [verification report](TEST-RESULTS.md).

Option B requires a compatible original IPK on your computer. Installing the original app on the TV first reproduces the tested setup, but is not an established technical prerequisite for Option A. Both modified packages use the same app ID; installing one over the other may replace the existing app. Back up before switching. Validate the separate custom app and manual WAM launch before enabling the Home hook. Neither route is an automatic installer.

### Common installation sequence

1. Read the prerequisites and recovery instructions (sections 1 and 6).
2. Choose A (neutral IPK) or B (local build with original graphics).
3. Install and validate the separate app using Dev Manager.
4. Prepare the WAM descriptor and test manual launch; configure LG Input Hook as in section 2.
5. Transfer and review the stand-in and boot hook using the [deployment checklist](INSTALLATION-OPTIONS.md#common-deployment-checklist), then enable Home integration only after successful validation.
6. Optionally configure firmware mitigation (section 5).

Reference files: [manifest](config/appinfo.json), [WAM descriptor](config/wam-launch.json), [stand-in](scripts/home-standin.sh), [boot hook](scripts/10-custom-home), [optional firmware hook](scripts/20-block-fw-updates). These are reference files, not an automatic installer.

> Experimental, unofficial and tested on one television only. Model and firmware are confirmed; the exact upstream launcher build remains unknown. This is a reconstruction of a working configuration, not a universal installer. Root access is required. Firmware blocking may prevent security updates. Never overwrite kernel, rootfs or TV service partitions. Do not install an unverified firmware package.



## Results

- **Custom launcher displayed as a home window, with working apps, sources and clock. Original startpage/launcher no longer displayed at all.**
- Home button mapped to the custom launcher through LG Input Hook (key code 773 on the tested TV).
- Return to launcher after closing apps and QuickStart+ wake tested successfully.
- Cold boot may initially display the previous HDMI input for approximately 15 seconds.
- Extended firmware blocking survived reboot. Update notifications stopped in repeated QuickStart+ tests, but can still appear after a network-connected cold boot.

## 1. Prerequisites and architecture

### Prerequisites (root access required)

**Root is mandatory for this Home replacement and firmware mitigation, even though the original launcher can run without root.** Developer Mode alone is insufficient for the system-level hooks described here.

1. Start with an already rooted LG webOS television. Rooting itself is outside the scope of this guide. For device-specific compatibility and rooting information, consult [Can I Root?](https://cani.rootmy.tv/) and the [webOS Homebrew documentation](https://www.webosbrew.org/). Do not downgrade or flash firmware based on this guide.
2. Install or verify [Homebrew Channel](https://github.com/webosbrew/webos-homebrew-channel), confirm root status, enable SSH and configure key authentication. Keep SSH restricted to your trusted local network; do not expose it to the internet. Avoid unauthenticated Telnet.
3. Verify root access with `id` (UID 0) and confirm that the installed Homebrew startup supports executable init.d hooks. Keep a recovery plan before changing Home behavior.

### Original launcher and credits

The starting launcher was [partridgeworks/webos-launcher](https://github.com/partridgeworks/webos-launcher), original app ID `works.partridge.webos-launcher`. Obtain the original package from [upstream releases](https://github.com/partridgeworks/webos-launcher/releases) or search for Launcher in Homebrew Channel. Upstream describes a webOS 6 / Chrome 79 target and MIT-licensed code; third-party icons have separate rights. This revision includes a JavaScript patch and an experimental neutral IPK via Releases, without the original third-party graphics. The upstream project is not responsible for our system-level modifications.

Our working local variant was installed as `com.webosbrew.launcher-test`. The original app remained installed but was no longer the Home key target. A local IPK has now been recovered; the precise upstream build and reproducible packaging procedure are not yet established; installing upstream alone does not reproduce our tested variant. Do not assume changing the ID alone is sufficient.

### Compatibility record

| Item | Tested configuration |
| --- | --- |
| Exact LG model | LG 55NANO919PA (2021) |
| Installed firmware | 03.53.45 |
| webOS SDK version | 6.5.3 |
| Board type | LM21U_DVB_EU |
| OTA ID | HE_DTV_W21U_AFADATAA |
| Original launcher | partridgeworks/webos-launcher |
| Local launcher ID | `com.webosbrew.launcher-test` |
| Root access | Confirmed; rooting method outside the scope of this guide |
| Homebrew version | Unconfirmed |
| Local app manifest version | 1.0.0 (not proof of upstream release version) |
| QuickStart+ | Enabled for normal operation |
| Hardware coverage | One TV only |

The upstream author's test on an OLED C1 with webOS 6.5 is not evidence that our TV is the same model. The firmware version in a pending update record is not the installed firmware version.

### System architecture

A rooted television, working root SSH, Homebrew Channel startup hooks under `/var/lib/webosbrew/init.d/`, and a compatible custom launcher are required. Keep an independent recovery route and backups. Do not disable SSH or change existing input hooks. Inspect existing mounts and scripts before installing anything.

The tested custom launcher app ID was `com.webosbrew.launcher-test`, installed under `/media/developer/apps/usr/palm/applications/`. This ID is specific to the tested setup; the experimental neutral IPK uses this same ID. A recovered JavaScript patch is included; the complete upstream project and assets are not supplied. The exact working WAM descriptor and installed manifest are recorded below. Validate the local app before attempting the native Home replacement.

The native LG Home executable is `/usr/bin/com.webos.app.home`. Rather than overwriting it, the working setup bind-mounts a shell stand-in over that path. The stand-in asks WebAppMgr to launch the custom app with `defaultWindowType` set to `home`, using a locally validated JSON descriptor. SAM remains responsible for native Home lifecycle events.

## 2. Validate the launcher first

### Home button mapping with LG Input Hook

On the tested TV, open LG Input Hook (`org.webosbrew.inputhook`) and press the remote's Home button to capture its key code. The observed configuration was:

| Setting | Tested value |
| --- | --- |
| Key code | `773` |
| Action | Launch App |
| Target app | Launcher (`com.webosbrew.launcher-test`) |

Select the custom launcher, not the original LG Home app (`com.webos.app.home`) or HomeConnect. Verify the captured key code on your own device rather than assuming `773` is universal. The tested mapping was confirmed in the LG Input Hook UI. Verify that pressing Home opens the custom launcher before proceeding.

Install and test your compatible launcher normally. Configure the Home button using LG Input Hook as described above. Verify apps, source switching and clock functionality. Do not proceed until a working WAM descriptor is available. The tested descriptor targeted `com.webosbrew.launcher-test` with instance ID `launcher-home-test`; its complete observed contents are reproduced below.

The tested manual launch command was:

```sh
luna-send -n 1 -w 8000 luna://com.palm.webappmanager/launchApp "$(cat /media/developer/launcher-home-prep/wam-launch.json)"
```

The descriptor must use the actual installed app path, the working app identity, instance ID `launcher-home-test` and the home window type. A minimal descriptor previously failed with error 1000 (missing launch parameters). **Do not invent a descriptor or enable the boot hook until manual launch succeeds.** The primary JSON is now confirmed. The alternate `.str` file has not been recovered and is not supplied.

A direct copy of the launcher under `com.webos.app.home` was unsuccessful: Luna bridge dependent features failed. Keep the actual launcher under its own app ID.

### Confirmed installed manifest and WAM descriptor

Read directly from the tested TV. The installed manifest uses `card`; the WAM descriptor uses `home`. Preserve the separate app identity. The following JSON is reformatted only.

`/media/developer/apps/usr/palm/applications/com.webosbrew.launcher-test/appinfo.json`:

```json
{
  "id": "com.webosbrew.launcher-test",
  "version": "1.0.0",
  "vendor": "works.partridge.webos-launcher",
  "type": "web",
  "main": "index.html",
  "title": "Launcher",
  "transparent": false,
  "icon": "icon.png",
  "mediumIcon": "icon.png",
  "largeIcon": "largeIcon.png",
  "iconColor": "#050505",
  "visible": false,
  "disableBackHistoryAPI": true,
  "lockable": false,
  "hasPromotion": false,
  "accessibility": {
    "supportsAudioGuidance": true
  },
  "defaultWindowType": "card",
  "handleScreenRemoteKey": true,
  "appDescription": "Prepared copy of the minimalist launcher",
  "appCategory": [
    "home"
  ],
  "bgColor": "#000000"
}
```

`/media/developer/launcher-home-prep/wam-launch.json`:

```json
{
  "appDesc": {
    "id": "com.webosbrew.launcher-test",
    "version": "1.0.0",
    "vendor": "works.partridge.webos-launcher",
    "type": "web",
    "main": "index.html",
    "title": "Launcher",
    "transparent": false,
    "icon": "icon.png",
    "mediumIcon": "icon.png",
    "largeIcon": "largeIcon.png",
    "iconColor": "#050505",
    "visible": false,
    "disableBackHistoryAPI": true,
    "lockable": false,
    "hasPromotion": false,
    "accessibility": {
      "supportsAudioGuidance": true
    },
    "defaultWindowType": "home",
    "handleScreenRemoteKey": true,
    "appDescription": "Prepared copy of the minimalist launcher",
    "appCategory": [
      "home"
    ],
    "bgColor": "#000000",
    "folderPath": "/media/developer/apps/usr/palm/applications/com.webosbrew.launcher-test"
  },
  "parameters": {},
  "launchingAppId": "",
  "launchingProcId": "",
  "instanceId": "launcher-home-test"
}
```

## 3. Native Home stand-in (reference implementation)

The following reconstructs the tested stand-in at `/media/developer/launcher-home-prep/home-standin.sh`. It requires the validated descriptor from section 2. Do not deploy it without that prerequisite.

```sh
#!/bin/sh
export PATH=/usr/bin:/usr/sbin:/bin:/sbin:$PATH
L=/media/developer/launcher-home-prep
LOG=/tmp/launcher-home-standin.log
log() { echo "$(date) home-standin[$$]: $*" >> "$LOG" 2>/dev/null; }
show() {
  for f in "$L/wam-launch.json" "$L/wam-launch.json.str"; do
    [ -f "$f" ] || continue
    r=$(/usr/bin/luna-send -n 1 -w 8000 \
      'luna://com.palm.webappmanager/launchApp' \
      "$(cat "$f")" </dev/null 2>&1 | tr -d '\n')
    case "$r" in
      *'"returnValue":true'*|*'"returnValue": true'*)
        log "Launcher accepted ($1)"; return 0 ;;
      *) log "Launch failed ($1): $(echo "$r" | cut -c1-200)" ;;
    esac
  done
  return 1
}
log "Stand-in started"
show start
for m in registerApp registerNativeApp; do
  /usr/bin/luna-send -i -a com.webos.app.home \
    "luna://com.webos.applicationManager/$m" '{}' </dev/null 2>&1 |
  while IFS= read -r line; do
    case "$line" in
      *'"event"'*relaunch*) show relaunch ;;
      *'"event"'*close*) log "Close event"; exit 0 ;;
      *'"returnValue"'*false*) log "Registration rejected: $m" ;;
      *'"returnValue"'*true*) log "Registration response: $m" ;;
    esac
  done
  log "$m ended"
done
while :; do sleep 60; done
```

The stand-in is a resident lifecycle process, not an additional wake watcher. The English log messages differ from the original tested German messages. The close handler exits its pipeline loop, not necessarily the entire stand-in; this behavior has not been redesigned or independently tested.

## 4. Boot race workaround

An earlier bind-mount-only solution failed when native Home was already running before the mount. The following reference hook, `/var/lib/webosbrew/init.d/10-custom-home`, mounts the stand-in and performs a bounded 60-second check for the original ELF executable. It sends TERM only to a matching native Home process, then lets SAM restart Home. It does not continuously poll after boot.

```sh
#!/bin/sh
L=/media/developer/launcher-home-prep
TARGET=/usr/bin/com.webos.app.home
LOG=/tmp/custom-home-boot.log
[ -x "$L/home-standin.sh" ] || exit 1
[ -s "$L/wam-launch.json" ] || exit 1
echo "$(date) Homebrew hook started" >> "$LOG"
if ! grep -q " $TARGET " /proc/mounts; then
    mount --bind "$L/home-standin.sh" "$TARGET" || exit 1
fi
(
    i=0
    while [ "$i" -lt 30 ]; do
        for p in /proc/[0-9]*; do
            pid=${p#/proc/}
            [ -r "$p/cmdline" ] || continue
            exe=$(readlink "$p/exe" 2>/dev/null)
            [ "$exe" = "$TARGET" ] || continue
            magic=$(head -c 4 "$p/exe" 2>/dev/null | od -An -tx1 | tr -d ' \n')
            if [ "$magic" = "7f454c46" ]; then
                echo "$(date) Native Home found: PID $pid" >> "$LOG"
                kill -TERM "$pid" 2>/dev/null
                exit 0
            fi
        done
        sleep 2
        i=$((i + 1))
    done
    echo "$(date) Boot check finished" >> "$LOG"
) >/dev/null 2>&1 &
exit 0
```

The reference adds prerequisite checks and translates logs; these edits have not been tested on hardware. Check syntax with `sh -n`, set executable permissions only after review, and retain backups outside the hook directory. Verify cold boot, Home key, app exit, HDMI switching and QuickStart+ wake. Do not assume compatibility with another firmware.

## 5. Firmware update notification mitigation

Disable automatic updates in the normal TV settings. On the tested TV the following settings were readable:

```sh
luna-send -n 1 luna://com.webos.settingsservice/getSystemSettings '{"category":"support","keys":["softwareUpdateEnable","automaticUpdate"]}'
```

The tested change was:

```sh
luna-send -n 1 luna://com.webos.settingsservice/setSystemSettings '{"category":"support","settings":{"softwareUpdateEnable":"false"}}'
```

It persisted but did not eliminate notifications by itself. Record the original value before changing it.

A stale update record under `/mnt/lg/cmn_data/swupdate/` contained a pending NSU download. Four XML files (Image_Update_Info.xml, Package_Update_Info.xml and their .backup copies) were moved to a backup directory under `/media/developer/`. This changed the notification wording but did not solve the problem. Do not blindly remove update files, particularly during an active update. No EPK was found under `/mnt` in the tested search; that does not prove none existed elsewhere.

### Built-in Homebrew block

The installed Homebrew startup script checked for `/var/luna/preferences/webosbrew_block_updates`. The marker was missing despite the expectation that blocking was enabled.

```sh
touch /var/luna/preferences/webosbrew_block_updates
```

After reboot, Homebrew bind-mounted a writable `/tmp/hosts` over `/etc/hosts` and mapped `snu.lge.com`, `su-dev.lge.com`, `su.lge.com` and `su-ssl.lge.com` to IPv4 and IPv6 loopback. This avoids writing the read-only root filesystem.

### Extended block

The following exact hook logic was tested at `/var/lib/webosbrew/init.d/20-block-fw-updates`:

```sh
#!/bin/sh
if grep -q ' /etc/hosts ' /proc/mounts; then
    if ! grep -q 'nsu.lge.com snu-dev.lge.com ngfts.lge.com' /etc/hosts; then
        printf '\n127.0.0.1 nsu.lge.com snu-dev.lge.com ngfts.lge.com\n::1 nsu.lge.com snu-dev.lge.com ngfts.lge.com\n' >> /etc/hosts
    fi
fi
/usr/sbin/iptables -C OUTPUT -d 156.147.69.32 -j REJECT 2>/dev/null ||
    /usr/sbin/iptables -I OUTPUT -d 156.147.69.32 -j REJECT
```

The extra endpoints were candidates discussed during troubleshooting, not independently verified as exclusive firmware infrastructure. Blocking them could affect other LG services. The IPv4 rule had zero matched packets when checked after reboot; its contribution is unproven. This hook depends on Homebrew having already mounted the writable hosts file. It does not retry if the mount is missing, and its duplicate check assumes both address lines are present together.

Check syntax, make the hook executable and inspect the resulting state after reboot:

```sh
cat /etc/hosts; /usr/sbin/iptables -L OUTPUT -n -v
```

### Observed test matrix

| Scenario | Notification |
| --- | --- |
| Original Homebrew block after cold boot | Appeared |
| Extended block, QuickStart+ wake | Absent in two successive tests |
| Extended block, network-connected cold boot | Appeared |
| Cold boot disconnected from network | Not observed |
| Network restored after boot | Not observed during test |

A startup timing race is plausible, not proven. Router-level filtering might help but was not tested. No guarantee against firmware installation is made. Do not accept update prompts if preserving root is your priority.

## 6. Recovery and rollback

Plan recovery before enabling any hook. Keep SSH available. To disable a custom hook, remove its executable permission or move it outside the init.d directory. For example, to disable the custom Home hook:

```sh
chmod -x /var/lib/webosbrew/init.d/10-custom-home
```

Restore the original Home key mapping through LG Input Hook. A full reboot should remove the temporary bind mount if no other hook recreates it. The original executable was not overwritten. This rollback sequence has not been tested end-to-end.

To disable the extended firmware hook, use `chmod -x /var/lib/webosbrew/init.d/20-block-fw-updates`. A full reboot clears its temporary firewall rule and hosts additions unless another component recreates them. Removing the Homebrew marker disables its built-in block on the next boot. Restore the original settings only if desired. Do not restore stale download metadata automatically. Re-enabling updates can result in loss of root.

## 7. Lessons from unsuccessful approaches

- A launcher copy impersonating `com.webos.app.home` lost app/source data and clock preferences; a Luna bridge call timed out. The separate installed app identity solved the observed UI problems.
- A bind mount alone did not replace an already running native Home process. The bounded ELF check in the later boot hook addressed that race on the tested TV.
- A proposed early systemd drop-in was not loaded; the relevant system directory became read-only. Do not rely on that attempt or run unnecessary daemon reloads.
- Persistent wake watchers and older autostart variants were abandoned. The final setup uses a native lifecycle stand-in and a bounded boot check, not an extra polling watcher.
- Disabling automatic updates, changing the support setting and moving cached XML alone did not eliminate update prompts. The extended network block helped during QuickStart+ tests, not reliably during a connected cold boot.

## 8. Related projects and publication notes

- **webOS Launcher (original project and foundation of this integration):** https://github.com/partridgeworks/webos-launcher
- Homebrew Channel: https://github.com/webosbrew/webos-homebrew-channel
- Related update-cache discussion: https://github.com/webosbrew/webos-homebrew-channel/issues/96
- CleanYourTV: https://github.com/lasharor/cleanyourtv-WebOS
- FW Block project site: https://ohmybahgosh.dev/fw-block/

The upstream launcher identity, installation options and code license were checked against their public repositories for this revision. Other references and endpoint provenance remain to be independently verified. This is not an official release or endorsement. Before treating this as a reproducible installation guide, confirm the local launcher build and changes, alternate descriptor if needed, endpoint provenance and recovery steps. Model, firmware, SDK and primary descriptor are now confirmed. These published experimental field notes are not a ready-to-run installer. No personal details or device identifiers are included. Contributions and compatibility reports are welcome.

## Original application and distribution limits

Obtain the original launcher from the [official upstream project](https://github.com/partridgeworks/webos-launcher) or its [releases](https://github.com/partridgeworks/webos-launcher/releases). This independent integration is not a replacement for upstream. The exact compatible upstream release has not been independently identified; the patch script checks the required input hash. Only the experimental neutral IPK is distributed via v0.5.1; the original-graphics edition must be built locally. The review patch includes bundled JavaScript. Inspection found a runtime PNG data URI constructor, not an embedded PNG payload. The [upstream third-party notice](https://github.com/partridgeworks/webos-launcher/blob/main/THIRD_PARTY_NOTICES.md) has been located; exact release correspondence remains unverified. The full SDK packaging workflow remains untested.

## Contributing & Acknowledgements

Compatibility reports, troubleshooting findings, documentation improvements and carefully reviewed pull requests are welcome. Please include your TV model, firmware and webOS version when reporting results, and remove private information from logs. Open an [issue](https://github.com/TischoBerlin/webos-custom-launcher-standin/issues) to share findings.

This project builds on the extensive groundwork of the open-source webOS community. Special thanks to:

- [CleanYourTV](https://github.com/lasharor/cleanyourtv-WebOS) and its contributors for their pioneering work on alternative Home integration for rooted LG TVs and for inspiring this project.
- The [webOS Homebrew community](https://github.com/webosbrew) for the tools, knowledge and groundwork that make these modifications possible.
- The [original webOS Launcher developers](https://github.com/partridgeworks/webos-launcher) for the launcher at the heart of this integration.
- ChatGPT by OpenAI for AI-assisted troubleshooting, technical analysis, script development, documentation and GitHub project preparation. The project maintainer performed the practical TV tests; AI assistance is not independent hardware validation or a guarantee of correctness.

## Disclaimer

This is an independent community project, not affiliated with, endorsed by, or supported by LG Electronics. LG and webOS are trademarks of LG Electronics. This project describes system-level modifications on rooted televisions. Review all scripts, commands and configuration files before use, keep backups and a recovery plan, and proceed at your own risk. No warranty is provided, and compatibility beyond the documented test device is not established. See the safety warning at the beginning of this document. This disclaimer is inspired by the [CleanYourTV project](https://github.com/lasharor/cleanyourtv-WebOS).
