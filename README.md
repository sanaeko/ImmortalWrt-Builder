# ImmortalWrt Builder — Generic x86-64 / EXT4 / EFI

GitHub Actions workflow for assembling an ImmortalWrt x86-64 image from the
official **ImageBuilder** and prebuilt packages (no source compilation).
Defaults are tailored to the requested configuration:

- Source: ImmortalWrt `v25.12.2` (input can be changed to another stable version tag)
- Target: `x86 / x86_64 / Generic`
- Filesystem: EXT4
- Boot image: combined EFI; outputs a zip containing the two-file VMDK pair (`.vmdk` descriptor + `-flat.vmdk` extent, LSI Logic, ESXi-ready) plus the `.img.gz` raw image (x86/64 sysupgrade uses the combined-efi raw image directly)
- RootFS partition: 4096 MiB
- Hostname: `SANAEKO-RT`
- LAN: `192.168.0.1/24`
- WAN: `eth0` using PPPoE (credentials from GitHub Secrets)
- LAN bridge: `br-lan`
- IPv6 enabled; DHCPv6 client on WAN and prefix delegation to LAN
- LuCI via Nginx (uHTTPd intentionally not selected)
- Themes: Argon and Vantage; Vantage selected by default
- LuCI applications: DDNS-Go, vlmcsd, PassWall, OpenClash, and WireGuard LuCI protocol support

## Add to GitHub

1. Create a new GitHub repository.
2. Copy the project files and directories into the repository.
3. Commit and push to the default branch.
4. In repository Settings → Actions → General, allow Actions.
5. In Settings → Actions → General → Workflow permissions, enable read/write permissions if required. The workflow also declares `contents: write`.
6. Open Actions → **ImmortalWrt x86-64 EXT4 build** → Run workflow.
7. Keep `v25.12.2` for the first build. Later, enter another official stable tag such as `v25.12.3` if published.

## How it builds

1. Downloads the official `immortalwrt-imagebuilder-<version>-x86-64.Linux-x86_64.tar.zst`.
2. Downloads the two Vantage packages from the upstream `v1.3.8` GitHub release
   and its signing key; verifies their SHA-256 checksums and the key fingerprint.
3. Copies the repository `files/` overrides (replacing build-time placeholders)
   into the image.
4. Runs `make image` with the official package feed; all packages (including
   PassWall cores and LuCI translations) are prebuilt APKs fetched from the
   ImmortalWrt download server.
5. Verifies the manifest contains the required packages and does not contain
   `uhttpd` or `luci-light`.
6. Collects firmware, manifest, config, metadata, logs and `SHA256SUMS`, then
   publishes a draft GitHub Release.

## Network file is intentional and editable

`files/etc/config/network` is copied into the image at build time. It is the authoritative uploaded network configuration.

Current topology assumption:
- `eth0` is WAN.
- LAN bridge members are listed in that file.
- LAN address is `192.168.0.1/24`.

**Check your physical NIC mapping before flashing.** If the router has multiple NICs and LAN ports are not represented by `eth1`, edit the bridge `list ports` entries in that file. Do not assume Linux interface numbering matches physical port numbering.

Workflow inputs `lan_ip` and `hostname` replace the placeholders in the uploaded network/first-boot files.

## Package compatibility and WireGuard naming

On current LuCI releases, the normal LuCI WireGuard integration is `luci-proto-wireguard` (with `wireguard-tools` and `kmod-wireguard`), rather than a standalone `luci-app-wireguard` application. This project therefore selects those current packages. It does not invent a package symbol named `luci-app-wireguard`.

The default `luci` metapackage is removed in favor of `luci-nginx` because `luci` depends on `luci-light`, which pulls in `uhttpd`. The x86 default package `default-settings-chn` is also removed because it depends on `default-settings` → `luci` → `luci-light` → `uhttpd`; its first-boot effects (timezone, NTP, `/usr/bin/ip` symlink, APK mirror) are reproduced by `files/etc/uci-defaults/99-builder-settings`. The image manifest is checked to ensure `luci-nginx` is present and `uhttpd`/`luci-light` are absent.

Third-party packages: only `luci-theme-vantage` and its zh-cn translation come from the upstream GitHub release (sha256 and key fingerprinted). All other packages, including PassWall, OpenClash, Argon and the PassWall core binaries, are taken from the ImmortalWrt official package feeds for the selected release.

## Nginx

The build selects `luci-nginx` and `nginx-ssl` (the latter provides the `nginx` virtual package), and explicitly removes uHTTPd. This uses the LuCI Nginx integration rather than running both web servers.

## Output

The workflow attaches to a draft GitHub Release tagged `firmware-<release>-x86_64-efi-<yyyyMMdd>-<run-number>` (date in UTC):
- EFI combined EXT4 VMDK in a single zip: `.vmdk` descriptor plus `-flat.vmdk` extent (ESXi-ready)
- EFI combined EXT4 raw image `.img.gz` for x86/64 sysupgrade (used directly by `sysupgrade`/LuCI; x86/64 has no separate `-sysupgrade.tar`)
- ImageBuilder `.config`
- Repository feed list (`repositories`)
- Firmware manifest and `profiles.json`
- Build metadata (`BUILD-INFO.txt`)
- ImageBuilder log
- `SHA256SUMS`

## RootFS size

`ROOTFS_PARTSIZE` is passed from the workflow input, in MiB. This sets the root filesystem partition size in the generated x86 combined image. It is not a separate OverlayFS quota. EXT4 uses the writable root filesystem directly; the effective free space depends on image contents and partition size.
