quest-x11 keeps Termux:X11's architecture. Its own changes are the XR pointer input mode and the package names.

## Modules

| Module | What it holds |
|---|---|
| `lorie` | The Android library with all the logic: the Java activity, preferences and input handling, and the native X server built from `src/main/cpp`. |
| `lorie-app` | The thin application that packages `lorie` as `dev.ixyz.questx11`, in two flavors: `standalone` and `sharedUid`. |
| `shell-loader` | The small program behind the `termux-x11` command, plus the Gradle task that builds the companion packages. |
| `shell-loader:stub` | Compile-time stand-ins for hidden Android classes (`ActivityThread`, `IActivityManager`, `IPackageManager` and others) that the loader and `lorie` call. They are never packaged. |

## How a session starts

```
Termux shell                         quest-x11 app (dev.ixyz.questx11)
────────────                         ─────────────────────────────────
termux-x11 :1
  └─ app_process runs Loader
       ├─ finds dev.ixyz.questx11
       ├─ checks its signing certificate
       └─ loads CmdEntryPoint from the app's APK
            ├─ starts the X server on :1
            └─ broadcasts ACTION_START ─────────▶ MainActivity receives the binder
                                                  ├─ getXConnection()  → X client socket
                                                  └─ windowChanged()   → Surface to draw on
X clients (XFCE, apps) ── draw ──▶ X server ── renders ──▶ Surface on screen
                                   X server ◀── input ─── LorieView / TouchInputHandler
```

1. `termux-x11` (from `shell-loader/scripts/termux-x11.in`) sets `CLASSPATH` to Termux's `libexec/termux-x11/loader.apk` and runs `com.termux.x11.Loader` with Android's `app_process`.
2. `Loader` asks the package manager for `dev.ixyz.questx11`, compares its certificate hash with the one compiled in, and loads `com.termux.x11.CmdEntryPoint` from the app's APK. All the server code lives in the app; the loader stays the same across versions.
3. `CmdEntryPoint` runs in a process owned by Termux's user, so X clients started from Termux can reach its socket. It starts the native X server and sends `com.termux.x11.CmdEntryPoint.ACTION_START`, addressed to `dev.ixyz.questx11`, carrying a binder that implements `ICmdEntryInterface`.
4. `MainActivity` takes the binder, opens an X connection with `getXConnection()` and passes its `Surface` with `windowChanged()`. The server renders into that surface.
5. Touch, controller, keyboard and mouse events go from `LorieView` through `TouchInputHandler` to the server as X input.

The `.aidl` files in `lorie/src/main/aidl` define the binder interfaces between the two processes.

## Native code

`lorie/src/main/cpp` builds the X server with CMake:

- The submodules are the upstream sources: `xserver`, `libx11`, `pixman`, `libxfont`, `xkbcomp`, `libepoxy` and their dependencies.
- `recipes/*.cmake` describe how to build each one for Android.
- `patches/*.patch` hold the changes Android needs in those sources.
- `lorie/` is Termux:X11's own code: the X server's input and output backends (`InitInput.c`, `InitOutput.c`, `InputXKB.c`), the renderer (`renderer.cpp`), clipboard, shared memory, and the JNI glue for the activity and the command entry point.

## Input and the XR pointer

`lorie/src/main/java/com/termux/x11/input/TouchInputHandler.java` picks a listener from the `touchMode` preference:

| Value | Mode |
|---|---|
| 1 | Trackpad |
| 2 | Simulated touchscreen |
| 3 | Direct touch |
| 4 | XR pointer |

The XR pointer is the `XrPointerListener` class in that file. The Quest reports the controller ray as hover events and the trigger as a finger touch. The listener:

- moves the cursor on `ACTION_HOVER_ENTER` and `ACTION_HOVER_MOVE` while nothing is pressed;
- on `ACTION_DOWN`, presses the left button at the ray's position and keeps the cursor there;
- turns the press into a drag only after the ray moves more than `CLICK_SLOP` (18 pixels in X screen coordinates);
- moves a second press within `DOUBLE_CLICK_TIMEOUT_MS` (350 ms) and `DOUBLE_CLICK_SLOP` (32 pixels) of the last click onto that click's spot, so double clicks register;
- releases the button on `ACTION_UP` and `ACTION_CANCEL`, and whenever the touch mode changes, so no button stays stuck.

The rules for hover, press stability and double clicks come from [MesmerPrism/quest-termux-lab](https://github.com/MesmerPrism/quest-termux-lab).

## Package names

| Name | Value | Set in |
|---|---|---|
| Application ID | `dev.ixyz.questx11` | `lorie-app/build.gradle`, `shell-loader/build.gradle` |
| Java namespace | `com.termux.x11` | `lorie/build.gradle` (kept, so syncs with Termux:X11 stay simple) |
| Companion package | `quest-x11` | `shell-loader/companion-package.gradle` |
| Termux package the scripts install into | `com.termux` | `embeddedApplicationId` in `shell-loader/build.gradle` |

`lorie` finds the application ID of the module that depends on it at build time and compiles it into `BuildConfig.APPLICATION_ID`, which is where `CmdEntryPoint` sends its broadcast.
