# Theory: godot-build-scripts

These are the Bash scripts the Godot team uses to build, package, sign and publish official engine releases for every supported platform. This describes commit `b6c02ee3` (28 November 2026).

## The core idea

A release is a large matrix: platform, CPU architecture, editor or export template, and scripting flavour. (An *export template* is the prebuilt player that a finished game ships inside.) The code handles this by splitting the work into three stages that communicate only through files on disk:

1. `build.sh` compiles. One source tarball goes into disposable Linux containers, and raw binaries land in `out/<platform>/`.
2. `build-release.sh` packages. It renames, links debug symbols, signs, zips and checksums into `releases/<version>/`, with Steam and web editor files in `steam/` and `web/`.
3. `publish-release.sh` distributes to GitHub, stores and package registries.

Each stage needs different trust and tools. Compilers live in containers, while Windows and macOS signing and most store credentials are used on the release manager's host. A store outage therefore does not force a recompile (my inference).

## How it works

Follow the 64-bit Windows editor through the scripts.

`build.sh` checks out Godot into `git/` and compares `version.py` with the requested `-v` value. It then runs Godot's `make_tarball.sh`. It downloads pinned libraries such as ANGLE into `deps/`. The `podman_run` string holds the shared container settings: the tarball mount, core count, build name and flavour flags.

The first container runs `build-mono-glue/build.sh`. It builds a Linux editor and runs it headless with `--generate-mono-glue` to produce C# bindings. "Mono" is the established C# flavour, "classical" has no C#, and "dotnet" is a separate, newer flavour. The output directory is mounted into every later container, so this step must come first.

The Windows container then runs `build-windows/build.sh`. It extracts the tarball and calls SCons, Godot's build tool, once per variant. After each group it copies `bin/*` to a named output folder and deletes `bin`. ARM64 adds `OPTIONS_LLVM`.

`build-release.sh` copies the result to its public name, calls `package_debugsymbols`, then `sign_windows`, and zips the editor with its console wrapper. Templates go into one `.tpz` archive with a `version.txt`.

`publish-release.sh` uploads every build to the `godot-builds` repository. Only `stable` versions continue to the main repository and Steam. The `-l` (latest stable) flag adds Epic and itch.io. Every release then continues to S3, NuGet, Android stores and Maven Central where configured, then the web editor.

## What to learn from it

**One immutable input for every build.** Each platform unpacks the same `godot.tar.gz` into a fresh directory, so platforms cannot diverge through local edits. In `build-android/build.sh`, `prepare_source` repeats this between build groups. Two things sit outside it: `build-dotnet/build.sh` clones a moving `godot-dotnet` branch, and packaging reads app bundles from the `git/` checkout.

**Generic scripts, specific images.** `build-macos/build.sh` reads `SWIFT_COMPILER`, `MACOS_SDK_PATH` and `EXTRA_LINK_FLAGS` from the container. `build-linux/build.sh` changes architecture by putting a different SDK first in `PATH`. The exceptions are `build-ios/build.sh` and `build-visionos/build.sh`, which hardcode Xcode paths.

**Correct order for symbols and signing.** Renaming an executable breaks its link to a separate symbol file. The script rewrites that link, and does so before signing because later edits would invalidate the signature:

```bash
package_debugsymbols() {
  # $1: destination zip, $2: debug symbols built by SCons, $3: renamed executable.
  local dsymname="$(basename $3).debugsymbols"
  cp $2 ${dsymname}
  llvm-objcopy --remove-section=.gnu_debuglink $3
  llvm-objcopy --add-gnu-debuglink=${dsymname} $3
  zip -q -9 "$1" ${dsymname}
  rm ${dsymname}
}
```

**Parallelise where the tool is serial.** Web linking with full link-time optimisation is single-threaded. `build-web/build.sh` gives each variant its own source tree and runs them in two background batches (five jobs, then four), each job getting `NUM_CORES / 5`. It waits on each process ID, so a failed job stops that script.

**Optional capabilities degrade; stable releases check first.** Missing Windows signing data disables signing with a message, so outsiders can still build. For stable releases, `publish-release.sh` checks the Git tag, token prefix and upload paths before uploading anything.

**Version text drives policy.** The build and publish scripts split `4.6-beta2` with `IFS=- read version status`. Status then chooses the publishing path, and `upload-horizon.sh` extracts it again to pick a store channel.

## Traps and limits

- **Failed containers do not stop `build.sh`.** Each run is piped into `tee`, and the script sets `set -e` without `pipefail`. The pipeline reports `tee`'s success. The final message is meant to say "check the logs", but its unescaped backticks run as commands, so it prints the last line of each log instead.
- **`-l` publishing looks broken.** The Epic and itch.io steps expect `macos.universal.zip`, but `build-release.sh` now creates separate `x86_64` and `arm64` archives. Without that file, `unzip` should fail after GitHub and Steam were updated, skipping later steps.
- **Image downloading is dead code.** `skip_download` starts at 1 and nothing sets it to 0, so `-f` has no effect. The run commands use `localhost/godot-*` images, which you must already have.
- **Dependency caching checks only that a directory exists.** Changing a pinned URL does not refresh `deps/`, and an interrupted download can leave a trusted directory. Downloads have no checksum check.
- **Configuration is copied once, with every secret in it.** The whole `config.sh` goes to `deps/keystore/` and is mounted into the Android container. Later changes are ignored until you delete that folder. The keystore path is also rewritten by prefixing `/root/keystore/`, which only works for a bare filename.
- **`-b all` leaves out the `dotnet` flavour.**
- **macOS signing is external and mandatory.** `sign_macos` calls `~/macos/notarize.sh`, which is not in this repository, and exits on failure.
- **Publishing is not transactional.** Play Store and Horizon failures are tolerated, but a Maven Central failure stops the script before the web editor upload. Maven's only gate is that `deps/keystore` exists, and `build.sh` always creates it.
- **It expects a person.** There are version prompts and `podman run -it`.

## How to use it in your own work

For a game, keep the three stages even with two platforms: `out/` for raw exports, `releases/` for signed archives, then a publish command. You can then retry an upload with the bytes you tested. For a video or AI pipeline, use a source bundle plus a pinned image as input and one output folder per variant.

Improve on the original where it is weak. Add `set -o pipefail`, include the version in dependency folder names, verify checksums, pass each container only the secrets it needs, and check that every expected artifact exists before the first upload. If an agent runs the pipeline, make publishing a separately approved step.

Use these as a reference if you ship a customised Godot engine. For an ordinary game, use the official export templates; the README says this repository is not for end users.

## Where to start reading

1. `config.sh.in`: shows most external services and credentials involved.
2. `build.sh`: read the `podman_run` line and the container calls below it.
3. `build-linux/build.sh`: the clearest form of the per-platform pattern.
4. `build-mono-glue/build.sh`: explains the one ordering dependency.
5. `build-web/build.sh`: the parallel exception.
6. `build-android/build.sh`: signing paths and source resets.
7. `build-release.sh`: the helper functions, then the classical section; other flavours largely repeat it.
8. `publish-release.sh`: stable-only checks and the order of irreversible steps.
