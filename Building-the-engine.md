You don't typically need to build a Flutter engine locally from source. The pre-built [engine binaries](https://github.com/flutter-tizen/engine/releases) are automatically downloaded when you're using the [flutter-tizen](https://github.com/flutter-tizen/flutter-tizen) tool.

The Tizen embedder implementation can be found in `//shell/platform/tizen`. For basic information on custom platform embedders, see [Platform embedding](https://flutter.dev/docs/resources/architectural-overview#platform-embedding).

## Setting up the development environment

- Follow steps 2-5 in [Setting up the Engine development environment](https://github.com/flutter/flutter/wiki/Setting-up-the-Engine-development-environment).
  - If you're using Ubuntu 20.04, install _python2_ first (`sudo apt install python`).
  - In step 4, use `"https://github.com/flutter-tizen/engine.git"` as the value of `"url"`.
  - If you encounter any issue during `gclient sync`, follow the instructions in [this comment](https://github.com/flutter-tizen/engine/issues/68#issuecomment-8237972260).
- Run `sudo apt install pkg-config libfreetype6-dev` to install required packages.
- Set HEAD of the engine repo (`src/flutter`) to [`origin`](https://github.com/flutter-tizen/engine)'s default branch. For example, if the current default branch is `flutter-2.0.1-tizen`,

  ```sh
  cd src/flutter
  git fetch origin
  git checkout flutter-2.0.1-tizen
  cd ..
  gclient sync -D
  ```

  Make sure to run `gclient sync` every time you switch HEAD.

- Install [tizen_tools](https://github.com/flutter-tizen/tizen_tools) in `src` directory.

  ```sh
  git clone https://github.com/flutter-tizen/tizen_tools.git
  cd tizen_tools
  ```

  Then, follow the instructions in [README](https://github.com/flutter-tizen/tizen_tools) to set up the toolchain.

- Disable unsupported build flags in the config file.

  ```patch
  --- a/build/config/compiler/BUILD.gn
  +++ b/build/config/compiler/BUILD.gn
  @@ -683,12 +683,9 @@ if (is_win) {
      default_warning_flags += [
        "-Wno-implicit-int-float-conversion",
        "-Wno-c99-designator",
  -      # Needed for compiling Skia with clang-12
  -      "-Wno-psabi",
      ]
      if (!is_fuchsia) {
        default_warning_flags += [
  -        "-Wno-non-c-typedef-for-linkage",
          "-Wno-deprecated-copy",
          "-Wno-range-loop-construct",
        ]
  ```

## Compiling the engine

Run the following commands in `src` directory.

- To build for **tizen-arm-release** (armel),

  ```sh
  flutter/tools/gn \
  --target-os linux \
  --linux-cpu arm \
  --no-goma \
  --target-toolchain `pwd`/tizen_tools/toolchains \
  --target-sysroot `pwd`/tizen_tools/sysroot/arm \
  --target-triple armv7l-tizen-linux-gnueabi \
  --runtime-mode release \
  --embedder-for-target \
  --disable-desktop-embeddings \
  --build-tizen-shell
  ninja -C out/linux_release_arm
  ```

- To build for **tizen-arm64-release** (aarch64),

  ```sh
  flutter/tools/gn \
  --target-os linux \
  --linux-cpu arm64 \
  --no-goma \
  --target-toolchain `pwd`/tizen_tools/toolchains \
  --target-sysroot `pwd`/tizen_tools/sysroot/arm64 \
  --target-triple aarch64-tizen-linux-gnu \
  --runtime-mode release \
  --embedder-for-target \
  --disable-desktop-embeddings \
  --build-tizen-shell
  ninja -C out/linux_release_arm64
  ```

- To build for **tizen-x86-debug** (emulator),

  ```sh
  flutter/tools/gn \
  --target-os linux \
  --linux-cpu x86 \
  --no-goma \
  --target-toolchain `pwd`/tizen_tools/toolchains \
  --target-sysroot `pwd`/tizen_tools/sysroot/x86 \
  --target-triple i586-tizen-linux-gnueabi \
  --runtime-mode debug \
  --embedder-for-target \
  --disable-desktop-embeddings \
  --build-tizen-shell
  ninja -C out/linux_debug_x86
  ```

If the build tool complains about missing _freetype2_ dependency, install _pkg-config_ and set the environment variable as follows:

```bash
export PKG_CONFIG_PATH=/usr/lib/x86_64-linux-gnu/pkgconfig
```

If successful, the compiled binaries (`libflutter_engine.so`/`libflutter_tizen.so`) should be generated in `out/linux_[mode]_[arch]`.

## Using local engines with the flutter-tizen tool

To test the engine you've just built, you can copy the binaries into the tool's cache directory (do not use the `--local-engine` option). For example, if your engine has been built for `tizen-arm-release`, you can use this command:

```bash
cp out/linux_release_arm/libflutter_*.so [flutter-tizen]/bin/cache/artifacts/engine/tizen-arm-release
```
