# ModAVDx264

ModAVD 新引擎（Windows）里 FFmpeg 静态链接的 x264（API 版本 0.148）的对应源码。x264 按 GPL-2.0-or-later 发布，这里提供它的源码。

源码放在 Release `v0.148` 的附件里，四样都取自 AOSP，原样未改：

- `x264-snapshot-20170103-2245.tar.bz2`：VideoLAN 的 x264 2017-01-03 快照，`x264.h` 里 `X264_BUILD` 是 148。来自 AOSP `platform/prebuilts/android-emulator-build/archive` 提交 `9b0bdade8b09267282fb901d21219ab6af013c60`，它的 `PACKAGES.TXT` 登记了这个快照。
- `x264-snapshot-20170103-2245-patches.tar.xz`：同一处的补丁，内含 `0001-Add-cross-compile-support-for-clang-cl.patch`。文件名沿用 AOSP 的写法，实际是没压缩的 tar。
- `aosp-build-x264.sh`：AOSP `platform/external/qemu` 提交 `3b6a6c01e3d78ff2c70950920aa4cebdf2ea3eb8` 的 `android/scripts/build-x264.sh`，即用上面两样构建 x264 的脚本。
- `x264-module-0.148.tar.gz`：AOSP 的 Bazel 注册表里的 x264 0.148 模块，即 `platform/build/bazel` 提交 `3085c55124eb9bcf544c56032d154a1c7b3bdbf6` 的 `registry/modules/x264/0.148` 目录。
- 校验和见附件 `SHA256SUMS.txt`。

新引擎用的 x264 是 AOSP 里 Google 编好的预编译库，Google 没有记录它的确切源码修订号。这里放的是 AOSP 为同一 API 版本（0.148）登记的上游源码和构建脚本。

---

Corresponding source for x264 (API version 0.148), which FFmpeg in the ModAVD new engine (Windows) links statically. x264 is distributed under GPL-2.0-or-later; this repository provides its source.

The source is attached to Release `v0.148`. All four files come unmodified from AOSP:

- `x264-snapshot-20170103-2245.tar.bz2`: VideoLAN's x264 snapshot of 2017-01-03, with `X264_BUILD` 148 in `x264.h`. It comes from AOSP `platform/prebuilts/android-emulator-build/archive` at commit `9b0bdade8b09267282fb901d21219ab6af013c60`, whose `PACKAGES.TXT` lists this snapshot.
- `x264-snapshot-20170103-2245-patches.tar.xz`: the patches from the same place, containing `0001-Add-cross-compile-support-for-clang-cl.patch`. The file keeps AOSP's name but is an uncompressed tar.
- `aosp-build-x264.sh`: `android/scripts/build-x264.sh` from AOSP `platform/external/qemu` at commit `3b6a6c01e3d78ff2c70950920aa4cebdf2ea3eb8`, the script that builds x264 from the two files above.
- `x264-module-0.148.tar.gz`: the x264 0.148 module of AOSP's Bazel registry, which is the directory `registry/modules/x264/0.148` of `platform/build/bazel` at commit `3085c55124eb9bcf544c56032d154a1c7b3bdbf6`.
- Checksums are in the attached `SHA256SUMS.txt`.

The x264 used by the new engine is Google's prebuilt library from AOSP, and Google did not record its exact source revision. This repository holds the upstream source and build script that AOSP registers for the same API version (0.148).
