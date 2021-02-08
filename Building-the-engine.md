You don't typically need to build a Flutter engine locally from source. The pre-built [engine binaries](https://github.com/flutter-tizen/engine/releases) are automatically downloaded when you're using the [flutter-tizen](https://github.com/flutter-tizen/flutter-tizen) tool.

## Setting up the development environment

- Follow steps 2-5 in [Setting up the Engine development environment](https://github.com/flutter/flutter/wiki/Setting-up-the-Engine-development-environment).
  - If you're on Ubuntu 20.04, install _python2_ first (`sudo apt install python`).
  - In step 4, use `"https://github.com/flutter-tizen/engine.git"` as the value of `"url"`.
- Run `sudo apt install pkg-config libfreetype6-dev` to install required packages.
- Set HEAD of the engine repo (`src/flutter`) to [`origin`](https://github.com/flutter-tizen/engine)'s default branch. For example, if the current default branch is `flutter-1.22-candidate.12-tizen`,

  ```sh
  cd src/flutter
  git fetch origin
  git checkout origin/flutter-1.22-candidate.12-tizen
  cd ..
  gclient sync -D
  ```

  You should run `gclient sync` every time you switch HEAD.

- Install [tizen_tools](https://github.com/flutter-tizen/tizen_tools) in `src` directory.

  ```sh
  git clone https://github.com/flutter-tizen/tizen_tools.git
  cd tizen_tools
  ```

  Then, follow the instructions in [README](https://github.com/flutter-tizen/tizen_tools) to set up toolchains.

- Remove the `-Wno-non-c-typedef-for-linkage` flag from `build/config/compiler/BUILD.gn` file.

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

Run the following commands in `src` directory.

- To build for `tizen-arm-release`,

  ```sh
  flutter/tools/gn \
  --target-os linux \
  --linux-cpu arm \
  --target-toolchain `pwd`/tizen_tools/toolchains \
  --target-sysroot `pwd`/tizen_tools/sysroot/arm \
  --target-triple armv7l-tizen-linux-gnueabi \
  --runtime-mode release \
  --enable-fontconfig \
  --embedder-for-target \
  --disable-desktop-embeddings \
  --build-tizen-shell
  ninja -C out/linux_release_arm
  ```

- To build for `tizen-x86-debug`, (the release mode is not supported for x86)

  ```sh
  flutter/tools/gn \
  --target-os linux \
  --linux-cpu x86 \
  --target-toolchain `pwd`/tizen_tools/toolchains \
  --target-sysroot `pwd`/tizen_tools/sysroot/x86 \
  --target-triple i586-tizen-linux-gnueabi \
  --runtime-mode debug \
  --enable-fontconfig \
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

To test the engine you just built, copy the binaries into the tool's cached artifacts directory (do not use the `--local-engine` option). For example, if your engine was built for `tizen-arm-release`, you can use this command:

```bash
cp out/linux_release_arm/libflutter_*.so [flutter-tizen]/bin/cache/artifacts/engine/tizen-arm-release
```
