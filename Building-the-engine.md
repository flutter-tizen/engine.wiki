You don't typically need to build a Flutter engine locally from source. The pre-built [engine binaries](https://github.com/flutter-tizen/engine/releases) are automatically downloaded when you're using the [flutter-tizen](https://github.com/flutter-tizen/flutter-tizen) tool.

## Setting up the development environment

- Follow steps 2-5 in [Setting up the Engine development environment](https://github.com/flutter/flutter/wiki/Setting-up-the-Engine-development-environment).
  - If you're on Ubuntu 20.04, install _python2_ first (`sudo apt install python`).
  - In step 4, use `"git@github.com:flutter-tizen/engine.git"` as the value of `"url"`.
- Run `sudo apt install pkg-config libfreetype6-dev` to install required packages.
- Set HEAD of the engine repo (`src/flutter`) to [`origin`](https://github.com/flutter-tizen/engine)'s default branch. For example, if the current default branch is `flutter-1.22-candidate.12-tizen`,

  ```bash
  cd src/flutter
  git fetch origin
  git checkout origin/flutter-1.22-candidate.12-tizen
  cd ..
  gclient sync -D
  ```

  You should run `gclient sync` every time you switch HEAD.

- `cd src/third_party/tizen_tools` and follow the instructions in [tizen_tools](https://github.com/flutter-tizen/tizen_tools) to set up toolchains.
- Modify `src/build/config/compiler/BUILD.gn` file as follows.

  ```patch
  @@ -692,7 +692,6 @@ if (is_win) {
      ]
      if (!is_fuchsia) {
        default_warning_flags += [
  -        "-Wno-non-c-typedef-for-linkage",
          "-Wno-deprecated-copy",
          "-Wno-range-loop-construct",
        ]
  ```

## Compiling the engine

`cd src` and run the following commands.

- To build for `tizen-arm-release`,<p>
  ```bash
  flutter/tools/gn \
  --target-os linux \
  --linux-cpu arm \
  --target-toolchain `pwd`/third_party/tizen_tools/toolchains \
  --target-sysroot `pwd`/third_party/tizen_tools/sysroot/arm \
  --target-triple armv7l-tizen-linux-gnueabi \
  --runtime-mode release \
  --embedder-for-target \
  --build-tizen-shell
  ninja -C out/linux_release_arm
  ```
- To build for `tizen-x86-debug`, (the release mode is not supported for x86)<p>
  ```bash
  flutter/tools/gn \
  --target-os linux \
  --linux-cpu x86 \
  --target-toolchain `pwd`/third_party/tizen_tools/toolchains \
  --target-sysroot `pwd`/third_party/tizen_tools/sysroot/x86 \
  --target-triple i586-tizen-linux-gnueabi \
  --runtime-mode debug \
  --embedder-for-target \
  --build-tizen-shell
  ninja -C out/linux_debug_x86
  ```
- To build for `tizen-arm64-release`, (warning: currently the arm64 build is broken)<p>
  ```bash
  flutter/tools/gn \
  --target-os linux \
  --linux-cpu arm64 \
  --target-toolchain `pwd`/third_party/tizen_tools/toolchains \
  --target-sysroot `pwd`/third_party/tizen_tools/sysroot/arm64 \
  --target-triple aarch64-tizen-linux-gnu \
  --runtime-mode release \
  --embedder-for-target \
  --build-tizen-shell
  ninja -C out/linux_release_arm64
  ```

If the build tool complains about missing _freetype2_ dependency, install _pkg-config_ (`sudo apt install pkg-config`) and set the environment variable as follows:

```bash
export PKG_CONFIG_PATH=/usr/lib/x86_64-linux-gnu/pkgconfig
```

If the build was successful, the compiled engine (`libflutter_linux_tizen.so`) can be found in `out/linux_[mode]_[arch]`.

## Using local engines with the flutter-tizen tool

Although `flutter-tizen` has built-in global options `--local-engine` and `--local-engine-src-path`, you cannot use them. Instead, you may drop the compiled binary into the tool installation directory directly. For example if your engine was built for `tizen-arm-release`, run this copy command:

```bash
cp [buildroot]/src/out/linux_release_arm/libflutter_linux_tizen.so \
  [flutter-tizen]/bin/cache/artifacts/engine/tizen-arm-release/libflutter.so
```
