# Building

> These steps are reconstructed from our working tree. **A build from a fresh sync has never been tried.** Please report gaps.

## Host
- Linux (we use Ubuntu 20.04 in WSL2). Soong needs more than 24 GB: we run with 40 GB RAM + 32 GB swap.
- Disk: about 225 GB (estimate: sources and output).
- `/usr/bin/xz` (the kernel build uses the host xz).

## 1. Sync
    mkdir lineage24 && cd lineage24
    repo init -u https://github.com/LineageOS/android.git -b lineage-24.0 --git-lfs
    cp <this folder>/pinned.xml .repo/manifests/lt02-pinned.xml
    repo init -m lt02-pinned.xml
    repo sync -c

pinned.xml fixes every project at the revision we used. Newer LineageOS revisions may need
the patches to be rebased.

## 2. Toolchains not in the 24.0 manifest
The kernel does not boot when built with the Android 17 clang. It needs:
- `prebuilts/clang/host/linux-x86/clang-r450784d`
- `prebuilts/gcc/linux-x86/arm/arm-linux-androideabi-4.9`

We copied both from a `lineage-20.0` tree into the same paths.

## 3. Add our changes
    mkdir -p .repo/local_manifests
    cp <this folder>/local_manifest.xml .repo/local_manifests/lt02wifi.xml
    repo sync -c
    <this folder>/../apply-patches.sh <this folder> <path to lineage24>

The manifest brings in the kernel, device tree and pxa-common. The script applies the patches to
the other LineageOS projects.

## 4. Proprietary files
The build needs `vendor/samsung/lt02wifi`: see `vendor/README.md`.

## GitHub Actions

The Actions workflow lives in [android_sm-t210_build](https://github.com/Mikon203/android_sm-t210_build).
It uses the same self-hosted EC2 runner style and schedules shutdown two minutes after each job.

Before running it, the runner needs at least 24 GiB combined RAM and swap and about 225 GiB free disk.
Stage the six files from the proprietary-files guide on the runner under
`$RUNNER_WORKSPACE/lt02wifi-proprietary/`, preserving the directory layout, for example
`vendor/firmware/mrvl/sd8787_uapsta.bin` and `lib/hw/gps.sirf.so`.
The Actions workflow copies these into the build tree; do not commit or upload those vendor files
to this public repository.

## 5. Patched WebView
Only for the `lineage-24.0` branch; the beta 1 tag does not have it.

    device/samsung/lt02wifi/webview/make-webview.sh

Run it before the first build and again after a WebView update (needs `python3`). It copies the
WebView from `external/chromium-webview` and changes it so pages draw with the OpenGL ES 2.0 GPU.
It stops if the WebView version differs from the one it was made for.
`LT02_STOCK_WEBVIEW=true` builds the stock WebView instead.

## 6. Build
    source build/envsetup.sh
    lunch lineage_lt02wifi-cp2a-userdebug
    m -k -j8

Output: `out/target/product/lt02wifi/{boot,recovery,system}.img` (system.img is an Android
sparse image; convert with `simg2img` before writing it with `dd`).
`m bacon` instead of `m` builds the flashable ROM zip.
