# open5gs-volte-images

Self-compiled container images for a single-host **Open5GS 4G EPC + IMS/VoLTE**
stack. Each image is built **from upstream source at a pinned stable tag** — no
third-party prebuilt images, no registry tokens — so the deployment owns its own
builds, versions, and baked-in modules.

Images are built by GitHub Actions and published to **GitHub Container Registry**
at `ghcr.io/1orz/<image>`.

## Images

| Image | Upstream | Pinned version | Base | Notes |
|---|---|---|---|---|
| [`open5gs`](open5gs/) | [open5gs/open5gs](https://github.com/open5gs/open5gs) | `v2.8.0` | debian:trixie-slim | One image → 8 NF daemons via `COMPONENT_NAME`; bundles mongosh + npm WebUI |
| [`kamailio`](kamailio/) | [kamailio/kamailio](https://github.com/kamailio/kamailio) | `6.1.3` | alpine:latest | IMS CSCFs + SMSC; `ims_ipsec_pcscf` with `ipsec_listen_addr6` |
| [`pyhss`](pyhss/) | [nickvsnetworking/pyhss](https://github.com/nickvsnetworking/pyhss) | `1.0.2` | python:3.11-alpine | IMS HSS (Cx/Sh) |
| [`rtpengine`](rtpengine/) | [sipwise/rtpengine](https://github.com/sipwise/rtpengine) | `mr26.1.1.9` | alpine:3.24 | Userspace media proxy (no kernel module); AMR transcoding |
| [`freeswitch`](freeswitch/) | [signalwire/freeswitch](https://github.com/signalwire/freeswitch) | `1.11.1` | debian:trixie-slim | AI application server; `mod_amrwb` + `mod_audio_stream` + `mod_verto` |

Upstream status as of **2026-08-02**: open5gs `v2.8.0`, kamailio `6.1.3` and
freeswitch `v1.11.1` are already the newest upstream releases (kamailio `6.0.7`
is newer *by date* but is the older 6.0 maintenance branch, not a successor to
6.1.3). pyhss has published no tag since `1.0.2`. Only rtpengine moved.

Each subdirectory holds a generic image (just the compiled software). Deployment
config + init scripts are **mounted at runtime**, not baked in.

## Pulling

```bash
docker pull ghcr.io/1orz/open5gs:2.8.0
docker pull ghcr.io/1orz/kamailio:6.1.3
docker pull ghcr.io/1orz/pyhss:1.0.2
docker pull ghcr.io/1orz/rtpengine:mr26.1.1.9
docker pull ghcr.io/1orz/freeswitch:1.11.1
```

Every image is also tagged `:latest`.

## Building

The [`build-and-push`](.github/workflows/build-images.yml) workflow runs on every
push to `main` and on manual dispatch. It builds each image for `linux/amd64` and
`linux/arm64` and pushes both the version tag and `latest` to GHCR using the
repository's built-in `GITHUB_TOKEN`.

> **arm64 caveat:** `open5gs`, `freeswitch`, and `rtpengine` compile from source
> and build for arm64 under QEMU emulation (slow; `rtpengine` ships x86-64 asm).
> If an arm64 build fails, set that image's `platforms:` in the workflow matrix
> to `linux/amd64` only.

Build a single image locally:

```bash
docker build -t ghcr.io/1orz/open5gs:2.8.0 ./open5gs
```
