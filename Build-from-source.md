The CI builds on Ubuntu, and these steps follow it. Building on another system needs the same tools.

## Requirements

| Tool | Version | Where it is set |
|---|---|---|
| JDK | 17 | `.github/workflows/debug_build.yml` |
| Android SDK | API 34 | `compileSdkVersion` in each module's `build.gradle` |
| Android NDK | 29.0.14206865 | `termuxX11NdkVersion` in `lorie/version.gradle` |
| CMake | 3.22 or newer | `lorie/src/main/cpp/CMakeLists.txt` |
| Python 3 and Bison | any recent | `find_package` calls in the same CMake file |
| Gradle | from the wrapper | `gradle/wrapper/gradle-wrapper.properties` |

Use `./gradlew`, not a Gradle installed on the system.

## Get the code

The X server and its libraries are Git submodules under `lorie/src/main/cpp`. Clone with them:

```sh
git clone --recurse-submodules https://github.com/ixyzdev/quest-x11
```

Or, in an existing clone:

```sh
git submodule update --init --recursive
```

Without the submodules, the native build fails.

## Build

Debug build:

```sh
./gradlew assembleDebug
```

`assembleDebug` also builds the companion package.

Release build, the same command the release workflow runs:

```sh
./gradlew assembleRelease :shell-loader:buildCompanionPackage
```

## Outputs

| File | Path |
|---|---|
| App | `lorie-app/build/outputs/apk/standalone/<buildType>/termux-x11-universal-<buildType>.apk` |
| App, shared user ID | `lorie-app/build/outputs/apk/sharedUid/<buildType>/termux-x11-universal-sharedUid-<buildType>.apk` |
| Companion `.deb` | `shell-loader/build/outputs/companion/quest-x11-<version>-all.deb` |
| Companion `pacman` package | `shell-loader/build/outputs/companion/quest-x11-<version>-any.pkg.tar.xz` |

The APK file names keep Termux:X11's `termux-x11-universal` prefix. The release workflow renames them to `quest-x11-<version>-...` when it attaches them.

## Signing

Every build type is signed with `lorie-app/testkey_untrusted.jks`, the same test key Termux:X11 uses. The shell loader records a hash of that certificate at build time and refuses to start an app signed with any other key.

Two consequences:

- An app you build installs over a release and works with a release's companion package, as long as the key file is unchanged.
- If you change the key, rebuild and reinstall both the app and the companion package.

## Version

`def version` in `lorie/version.gradle` holds the Termux:X11 version that quest-x11 is based on. Local builds use it as is. The release workflow replaces it with the release version just before building, without committing the change, so the weekly sync with Termux:X11 never conflicts on that line.

## Generated code

`lorie/build.gradle` generates `Prefs.java` from `lorie/src/main/res/xml/preferences.xml`. A new preference only needs its entry in that XML file and its strings; the Java accessor is created on the next build.
