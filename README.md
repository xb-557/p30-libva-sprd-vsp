# p30-libva-sprd-vsp (`sprd_vsp_drv_video.so`, package `libva-sprd-vsp`)

Standalone, open-source (MIT) VA-API (`libva`) hardware video decode driver for UNISOC UMS9230 (T606) VSP IP20 on mainline Linux (`/dev/sprd_vsp`), targeting Teclast P30 (P5Y6) and compatible devices.

Requires a mainline kernel exposing `/dev/sprd_vsp`, the VSP IOMMU domain and `/dev/dma_heap/system-uncached` (see the companion kernel patch series). The non-free vendor codec libraries are **not** included in this repository; you must provide them from your own device firmware.

## P30 playback limits and regression test

The decoder advertises up to 1920×1088 for 8-bit H.264, HEVC Main, VP8 and VP9 Profile 0.
AV1 and 4K require software decoding. On Thorium 159, AV1 used dav1d and 4K VP9 used libvpx.
AVC and HEVC allocate scratch space on demand. Sessions release surplus idle picture mappings
between frames to reduce pressure on the shared 256 MiB VSP address range.

Run on the tablet with the installed driver and a free render node.

```sh
cc tests/test_decode_caps.c -o /tmp/p30-decode-caps -lva -lva-drm
LIBVA_DRIVER_NAME=sprd_vsp /tmp/p30-decode-caps
```

## Features

- **H.264 / AVC decode** (`VAProfileH264ConstrainedBaseline`, `VAProfileH264Main`, `VAProfileH264High`) via VA-API stateless-to-Annex-B SPS/PPS reconstruction (`src/h264_bitstream.c`) and UNISOC VSP IP20 backend (`src/vsp_backend.c`).
- **HEVC / H.265 Main decode** (`VAProfileHEVCMain`) via VPS/SPS/PPS reconstruction (`src/hevc_bitstream.c`). Only streams that code their short-term reference picture set inline in each slice header are reconstructible — VA-API does not expose RPS contents, so an SPS-carried RPS is rejected with `VA_STATUS_ERROR_UNSUPPORTED_PROFILE` instead of decoding garbage. Output geometry follows the stream's CTB size (16/32/64), not a fixed 64.
- **VP8 decode** (`VAProfileVP8Version0_3`) and **VP9 Profile 0** (`VAProfileVP9Profile0`) as whole-frame submissions to `libomx_vpxdec_hw_sprd.so` / `libomx_vp9dec_hw_sprd.so`. The frontend accepts Chromium whole-frame buffers with a 3- or 10-byte header offset and rebuilds the VP8 uncompressed frame tag that FFmpeg strips and derives `first_part_size` from the token-partition sizes.
- All four codecs are advertised automatically whenever their vendor `.so` plus `libp30.so` are present; no `P30_VSP_ENABLE_WIP` is needed any more.
- **NV12 DMA-BUF output** keeps the pitch and UV offset stable after PRIME export. Matching layouts use direct output. For a mismatch, the VSP decodes to a separate reference buffer and the CPU copies visible rows into the exported layout. This avoids green bands and shifted chroma in Chromium-based players.
- **CPU readback fallback**: implements `vaDeriveImage` / `vaGetImage` (`VA_FOURCC_NV12`) for tools such as `ffmpeg -hwaccel vaapi ... -f null -`.
- **Runtime vendor codec probing**: probes `$P30_VSP_LIB_DIR` (default `/usr/lib/p30/vsp`) at `vaInitialize()` time for `libp30.so` and `libomx_*dec_hw_sprd.so`; each codec is advertised only when its own library is present.
- **Multi-minor ABI exports**: exports `VA_DRIVER_INIT_FUNC` along with ABI-compatible entry points for VA-API 1.14, 1.17, 1.18, 1.20, and 1.22.

## Runtime Prerequisites on Target Device

1. Mainline Linux kernel with `/dev/sprd_vsp` (IP20), `sprd-iommu` VAU, and `/dev/dma_heap/system-uncached` (or `/dev/dma_heap/system`).
2. Prepared vendor userspace runtime in `/usr/lib/p30/vsp` (or custom path via `P30_VSP_LIB_DIR`):
   - `libp30.so` (glibc compatibility bridge)
   - `libomx_avcdec_hw_sprd.so` (patched to `0xc000` MMIO window)
   - `libomx_hevcdec_hw_sprd.so` (patched to `0xc000` MMIO window) for HEVC Main
   - Optional future codecs: `libomx_vpxdec_hw_sprd.so`, `libomx_vp9dec_hw_sprd.so`

## Environment Variables

| Variable | Default | Description |
|---|---|---|
| `LIBVA_DRIVER_NAME` | auto | Optional override. The driver is normally found automatically through the installed `panfrost_drv_video.so` / `sprd_drv_video.so` symlinks (libva derives the name from the DRM driver on the render node). |
| `P30_VSP_LIB_DIR` | `/usr/lib/p30/vsp` | Directory containing `libp30.so` and `libomx_*dec_hw_sprd.so`. |
| `P30_VSP_DEBUG` | `1` | Log verbosity (`0` = silent, `1` = errors/warnings, `2` = verbose NAL/IOVA trace). |
| `P30_VSP_ENABLE_WIP` | `0` | Legacy gate, now unused: all four codecs advertise on library presence alone. |

## Build & Install

### Debian / Ubuntu (aarch64 native)

```bash
sudo apt-get update
sudo apt-get install -y build-essential meson ninja-build pkg-config libva-dev libdrm-dev linux-libc-dev vainfo

meson setup build --prefix=/usr --buildtype=release
meson compile -C build
meson test -C build --print-errorlogs
sudo meson install -C build
```

This installs `sprd_vsp_drv_video.so` (and optional symlinks `sprd_drv_video.so`, `panfrost_drv_video.so`) into `/usr/lib/aarch64-linux-gnu/dri/`.

### Arch Linux ARM (aarch64 native)

```bash
sudo pacman -S --needed base-devel meson ninja pkgconf libva libva-utils linux-api-headers

meson setup build --prefix=/usr --buildtype=release
meson compile -C build
meson test -C build --print-errorlogs
sudo meson install -C build
```

Or package with the included `packaging/arch/PKGBUILD`:

```bash
cd packaging/arch
makepkg -si
```

### Fedora (aarch64 native)

```bash
sudo dnf install -y gcc meson ninja-build pkgconf-pkg-config libva-devel libva-utils kernel-headers

meson setup build --prefix=/usr --buildtype=release
meson compile -C build
meson test -C build --print-errorlogs
sudo meson install -C build
```

A packaging stub is provided in `packaging/fedora/libva-sprd-vsp.spec`.

### Host Unit Tests Only (no `libva` headers required)

```bash
gcc -std=gnu11 -O2 -Wall -Wextra -Werror -DH264_BITSTREAM_STANDALONE \
    -Isrc src/h264_bitstream.c tests/test_h264_bitstream.c -o test_h264_bitstream
./test_h264_bitstream

gcc -std=gnu11 -O2 -Wall -Wextra -Werror \
    -Isrc src/hevc_bitstream.c tests/test_hevc_bitstream.c -o test_hevc_bitstream
./test_hevc_bitstream
```

## Packaging

This repository contains the MIT-licensed driver sources and packaging recipes:

| Path | Contents |
|---|---|
| `packaging/arch/PKGBUILD` | Arch Linux ARM package (`libva-sprd-vsp`) |
| `packaging/fedora/libva-sprd-vsp.spec` | Fedora package spec |
| `PROGRESS.md` | Development and verification log |

The non-free vendor runtime (`libp30.so` and the four `libomx_*dec_hw_sprd.so`
libraries) is intentionally **not** part of this repository. The companion
`p30-mainline` repository holds a local packaging helper (`pack_vaapi.py`) that
can combine a built driver with vendor libraries installed from your own device
backup; never redistribute those vendor binaries.

## Browser and player configuration

Hardware decode needs `/dev/sprd_vsp` and `/dev/dma_heap/*` to be accessible to
the desktop user; the companion `p30-mainline` repository ships a udev rule
granting `root:video 0660`. Beyond that:

- **Chrome and Thorium 159 on P30** with driver 0.1.0-6: HEVC Main and
  VP8 720p use `VaapiVideoDecoder` across clip loops. At a new HEVC IDR
  the driver recreates the vendor session to clear stale references.
  H.264 and VP9 also passed at 720p. The stock Arch Chromium package
  tested on P30 lacks VA-API support. Restart browsers after upgrading.
- **Firefox ESR**: the RDD sandbox only whitelists `/dev/dri` and denies
  `/dev/dma_heap/*`, so hardware decode needs the RDD sandbox off (same
  requirement as `nvidia-vaapi-driver`). The `p30-mainline` board package ships
  `/usr/local/bin/firefox-esr` (wrapper exporting `MOZ_DISABLE_RDD_SANDBOX=1`),
  an overridden desktop entry, `/etc/environment.d/90-p30-video.conf`, and
  `/etc/firefox-esr/policies/policies.json` with the VA-API prefs.
- **mpv**: `/etc/mpv/mpv.conf` sets `hwdec=auto-safe`, `gpu-api=opengl`,
  `profile=fast` and `vd-lavc-film-grain=gpu`. `gpu-api=opengl` matters because
  Mesa ships the `llvmpipe` Vulkan ICD on this image; leaving the default makes
  mpv pick software Vulkan and drop most 1080p AV1 frames.

### AV1

VSP IP20 has no AV1 decode block and Mali-G57 has no video decode engine, so AV1
stays on the 8-core `libdav1d` `neon_dotprod` path. Measured on device: full
1080p AV1 decode takes 11.3 ms/frame (89 fps), while a single Mali-G57 compute
kernel for AV1 CDEF alone costs 71 ms. `av1-gpu-exp/` holds the Phase 0
experiment that established this; it is not part of the driver.

## Verification on Device

```bash
# 1. Inspect advertised profiles (no environment variables needed)
vainfo --display drm --device /dev/dri/renderD128

# 2. Headless hardware decode test via FFmpeg
ffmpeg -hwaccel vaapi -hwaccel_device /dev/dri/renderD128 \
    -i sample_1080p.mp4 -f null -

# 3. Zero-copy Wayland / Panfrost playback via mpv
mpv --hwdec=vaapi sample_1080p.mp4
```

Two suites live in `tests/` and run entirely on the device:

```bash
# 8 gates / 35 checks: 4-codec matrix, GOP & B-frame structures, HEVC CTB
# alignment, dynamic resolution, MV-ring soak, throughput, concurrency,
# session lifecycle, mpv zero-copy.
bash tests/p30_vaapi_suite.sh

# Chrome + Firefox acceptance: CDP decoder name, canvas pixel readback and
# the sprd-vsp hardware IRQ counter per codec.
python3 tests/p30_browser_vaapi_test.py
```

## Project Layout

```text
p30-libva-sprd-vsp/
├── meson.build
├── meson_options.txt
├── PROGRESS.md
├── README.md
├── LICENSE
├── src/
│   ├── vsp_drv.h           # VA-API driver context, object tables, codec caps
│   ├── vsp_drv.c           # VA-API vtable, DMA-BUF surfaces, DRM PRIME 2 export
│   ├── h264_bitstream.h    # Stateless -> Annex-B SPS/PPS/slice reconstructor API
│   ├── h264_bitstream.c    # Exp-Golomb bitwriter, EPB, SPS/PPS & slice assembly
│   ├── hevc_bitstream.h    # Stateless -> Annex-B VPS/SPS/PPS reconstructor API
│   ├── hevc_bitstream.c    # HEVC bitwriter, 2-byte NAL header, PTL, VPS/SPS/PPS
│   ├── vsp_backend.h       # UNISOC VSP IP20 backend API (libva-independent)
│   └── vsp_backend.c       # /dev/sprd_vsp IOVA, DMA heap, dlopen & codec-generic decode
├── tests/
│   ├── test_h264_bitstream.c
│   ├── test_hevc_bitstream.c
│   ├── p30_vaapi_suite.sh      # 8-gate / 35-check on-device acceptance
│   └── p30_browser_vaapi_test.py  # Chrome & Firefox VA-API acceptance
├── av1-gpu-exp/                # Phase 0 AV1 GPU-compute feasibility study
└── packaging/
    ├── arch/PKGBUILD
    └── fedora/libva-sprd-vsp.spec
```

## License

The driver, tests and AV1 experiment sources are released under the MIT
License; see `LICENSE` and the SPDX headers in each source file.

## P30 HEVC Main hardware encoding

Driver 0.1.0-5 supports linear NV12, CBR and I/P pictures up to 1280×720.
Prepare your own P5Y6 lib64/libomx_hevcenc_hw_sprd.so with
p30-mainline/vsp/prepare_decoder.py and install the converted library beside
libp30.so in /usr/lib/p30/vsp. Restart clients to refresh VA profiles.
The vendor encoder generates VPS/SPS/PPS. Packed headers are unsupported.

```sh
LIBVA_DRIVER_NAME=sprd_vsp ffmpeg -vaapi_device /dev/dri/renderD128 \
  -f lavfi -i testsrc2=s=1280x720:r=30 -frames:v 90 -vf format=nv12,hwupload \
  -c:v hevc_vaapi -bf 0 -g 45 -b:v 2M test.hevc
ffmpeg -xerror -i test.hevc -f null -
```

On P5Y6, 640×360 and 1280×720 each produced 90 decodable frames and
90 VSP interrupts. Chrome 159 on this P30 returned unsupported from WebCodecs
VideoEncoder.isConfigSupported for both hvc1.1.6.L93.B0 and hev1.1.6.L93.B0
at 640×360 with constant and variable bitrate. The H.264 control encoded
and verified 12/12 frames per mode. Use FFmpeg hevc_vaapi for HEVC.

## P30 H.264 hardware encoding

Use your own P5Y6 vendor encoder. Prepare it with the updated
`vsp/prepare_decoder.py` from p30-mainline, then install the converted
`libomx_avcenc_hw_sprd.so` next to `libp30.so` in `/usr/lib/p30/vsp`.
The encoder is optional and is not included in the public packages.
Driver 0.1.0-3 accepts linear NV12 up to 1280×720 with CBR or VBR.
Constrained Baseline and Main use the same progressive I/P CAVLC subset.
The driver adapts the vendor SPS for Main compatibility. CABAC and B frames
are unavailable. For VBR the driver tracks spent bits and updates the VSP
target every 15 frames. Peak bitrate is a control target, not a hard cap.
Use raw Annex B output. The encoder generates its own headers. The FFmpeg
packed-header warning is expected.

```sh
ffmpeg -vaapi_device /dev/dri/renderD128 -f lavfi -i testsrc2=s=640x360:r=30 \
  -vf format=nv12,hwupload -frames:v 45 -c:v h264_vaapi \
  -profile:v constrained_baseline -b:v 800k -bf 0 sample.h264
ffprobe -v error -count_frames -show_entries stream=width,height,nb_read_frames sample.h264
```

Install `p30-gbm` from `p30-packages` for the shared NV12 backend. It requires
Mesa, `libva-sprd-vsp >= 0.1.0-3` and your locally prepared `p30-vsp-vendor`.
For portable Thorium, set `GBM_BACKENDS_PATH=/usr/lib/p30/gbm GBM_BACKEND=p30`
in its launcher. Chrome is optional.

When migrating from `p30-chrome-vsp` 1-3 or earlier, first remove that package
with `sudo pacman -R p30-chrome-vsp` to release the shared library path.
Build and install `p30-gbm` with `makepkg -si` in its recipe directory.

Install your preferred browser separately. For example, to select the backend
for one Chromium desktop launcher, keep its existing arguments and prefix
the executable with the two GBM variables:

```ini
Exec=/usr/bin/env GBM_BACKENDS_PATH=/usr/lib/p30/gbm GBM_BACKEND=p30 /usr/bin/chromium %U
```

For Chrome or Thorium, use the executable and arguments from its own launcher.
Chrome 159 encoding tests also used
`--enable-features=AcceleratedVideoEncoder,ChromeOSHWVBREncoding`.
Available codecs depend on the browser build. Restart the browser fully.

For direct testing from the driver repository use

```sh
GBM_BACKEND=p30 GBM_BACKENDS_PATH=/usr/lib/p30/gbm python tests/p30_browser_vaapi_test.py --only chrome
```

Use WebCodecs with `avc1.42001f` or `avc1.4d001f`, constant or variable bitrate and
`hardwareAcceleration: 'prefer-hardware'`. At 640×360 and 800 kbit/s the
test checks 12 decoded black/white frames and counts VSP interrupts.
All four H.264 cases passed on Chrome 159. VP8 and VP9 remain decode-only.
Arch Linux ARM Chromium 159.0.8154.112 returned unsupported for the same
CBR test with zero VSP interrupts. The working result applies to Google Chrome
159.0.8154.112. Driver 0.1.0-4 handles trailing macroblock padding, repeats SPS/PPS
on vendor-generated IDRs and forwards updated CBR targets. Individual sites
and real network congestion remain untested.

Run `python tests/p30_webrtc_test.py` in the P30 Wayland session with
Chrome 159 and the P30 GBM backend installed. Close other VSP workloads.
The test uses a synthetic canvas and two local peers with no STUN server.
It requests H.264 at 360p, 540p and 720p, then changes the sender limit
from 1.6 Mbit/s to 550 kbit/s. It checks visible resolution, advancing
frame counts and aggregate VSP interrupts. IRQ counts are indirect evidence.
For diagnosis also inspect Chrome's VA-API logs for decoder fallback.

P5Y6 vendor_a contains libomx_vpxenc_hw_sprd.so in lib and lib64. The
64-bit library exports VP8EncInit, VP8EncStrmEncode and VP8EncRelease.
No VP9 encoder exports were found. The stock Codec2 XML lists only
decoders for both codecs. VP8 produced a 32-byte IVF header but timed out
on the first frame (VSP_INT_RAW 0xc, zero output bytes). The 32-bit and 64-bit
P5Y6 libraries share the same 4576-byte VP8 command table. The 64-bit
probe wrote a partial header but no second partition. Keeping the VSP
runtime active did not resolve the timeout. Keep VP8 encode disabled. Do not distribute the vendor library here.

On existing P30 installations with /usr/lib/dri aliases pointing into
/usr/lib/aarch64-linux-gnu/dri, build the driver package from packaging/arch
with `P30_DRIVER_DIR=/usr/lib/aarch64-linux-gnu/dri makepkg`. On a stock Arch
layout, use the default directory. Keep your previous package for rollback.

## HEVC Main streams with SPS reference sets

Arch release 0.1.0-7 includes `p30-hevc-inline`. For other builds enable
`-Dhevc_inline=enabled` with GStreamer codec parsers 1.28 or newer.
VA-API omits the SPS reference lists. This filter runs before VA-API,
expands them into slice headers and copies the coded picture data.
It accepts Annex B video on stdin and emits Annex B video on stdout.
Use a new output file and keep the source.

```bash
set -o pipefail
ffmpeg -v error -i input.mkv -map 0:v:0 -c:v copy -bsf:v hevc_mp4toannexb -f hevc - |
  p30-hevc-inline > inline.hevc
LIBVA_DRIVER_NAME=sprd_vsp mpv --hwdec=vaapi inline.hevc
```

The raw video file has no audio, subtitles or container timestamps.
This is an explicit preprocessing step. Browser playback is unchanged.
For SPS reference expansion use single-layer 8-bit 4:2:0 Main with one
temporal layer and one slice per picture. Custom SPS scaling lists and
long-term references are unsupported. Discard partial output on error.
The filter does not repair missing frames in a damaged source.
Run `P30_TEST_VAAPI=1 bash tests/test_hevc_inline.sh` to compare decoded
frames with FFmpeg and libx265 on the tablet.

### Browser color regression test

Run in the P30 Wayland session with the same GBM environment as the desktop launcher.
Use an absolute executable path. The test needs FFmpeg with libx264, libx265 and libvpx.

```sh
python3 tests/p30_browser_vaapi_test.py --bars --chrome /path/to/Thorium.AppImage
```

The test embeds local SMPTE bars and compares software and hardware canvas samples
at 854×480, 960×540, 1280×720 and 1920×1080 for H.264, HEVC, VP8 and VP9.
Hardware runs require platform decoding, VSP interrupts and a maximum channel
difference of 45 or less across the 64×36 sample grid.
