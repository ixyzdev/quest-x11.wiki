## What you need

- A Meta Quest headset with developer mode on, so it accepts APKs from a PC (`adb install`) or from SideQuest.
- [Termux](https://github.com/termux/termux-app/releases) installed on the headset.
- The files of the [latest quest-x11 release](https://github.com/ixyzdev/quest-x11/releases/latest).

Each release carries four files:

| File | What it is |
|---|---|
| `quest-x11-<version>-universal.apk` | The app. Install this one. |
| `quest-x11-<version>-universal-sharedUid.apk` | The app, running inside Termux's own process. See [Avoiding slowdowns](#avoiding-slowdowns). |
| `quest-x11-<version>-all.deb` | The companion package for Termux (`apt`). |
| `quest-x11-<version>-any.pkg.tar.xz` | The same companion package, for Termux installs that use `pacman`. |

## Install

1. Install the app from a PC:

   ```sh
   adb install quest-x11-<version>-universal.apk
   ```

   It installs as `dev.ixyz.questx11`, so it can sit next to the official Termux:X11. On the headset it shows up under the apps from unknown sources.

2. In Termux, enable the graphical repository and install a desktop. XFCE is the usual starting point:

   ```sh
   pkg install x11-repo
   pkg install xfce
   ```

3. Copy the `.deb` into Termux's home and install it:

   ```sh
   apt install ./quest-x11-<version>-all.deb
   ```

   It provides `termux-x11` and `termux-x11-preference` for this app and replaces Termux's `termux-x11-nightly` package, which points at the official app.

Install the app and the companion package from the **same release**. The `termux-x11` command checks the app's signature against the one recorded when the package was built and stops if they differ.

## Start the desktop

From Termux:

```sh
termux-x11 :1 -xstartup "dbus-launch --exit-with-session xfce4-session"
```

Then open quest-x11 from the app library. The desktop appears in the app's window.

If `dbus-launch` fails, start the session directly with `-xstartup "xfce4-session"`. To avoid typing the session every time, put `export TERMUX_X11_XSTARTUP="xfce4-session"` in `~/.bashrc` and run plain `termux-x11 :1`.

## Use the controller as a mouse

Switch the touch mode to **XR pointer**, either in the app (Preferences, Input, Touch mode) or from Termux:

```sh
echo '"touchMode"="XR pointer"' | termux-x11-preference
```

In this mode:

| You do | The desktop gets |
|---|---|
| Aim the ray without pressing | The cursor follows the ray. |
| Press and release the trigger | A left click where the ray was when you pressed, even if the ray shook a little. |
| Press, then move the ray more than a few pixels | A drag that follows the ray until you release. |
| Two quick presses close together | A double click on the spot of the first one. |
| Scroll with the controller | Scrolling. |

The other modes (Trackpad, Simulated touchscreen, Direct touch) are Termux:X11's and behave as its README describes. In Direct touch the ray's hover opens touches that never end, which leaves the left button pressed; the XR pointer mode exists to fix that.

To flip the scroll direction, turn on **Invert scrolling** in the input preferences.

## Avoiding slowdowns

Android gives less CPU time to apps that are not on screen. Once the quest-x11 window has focus, Termux counts as a background app and the desktop programs running in it can slow down.

`quest-x11-<version>-universal-sharedUid.apk` runs as part of Termux, so Android treats both as one app. It only installs next to a Termux built from [termux-app's GitHub releases](https://github.com/termux/termux-app/releases): a shared user ID requires the same signing key, and the F-Droid and Google Play builds of Termux use other keys.

## Commands that name the package

Termux:X11's documentation uses the package `com.termux.x11`. For quest-x11, change only the package; class and action names stay the same:

```sh
am start --user 0 -n dev.ixyz.questx11/com.termux.x11.MainActivity
am broadcast -a com.termux.x11.ACTION_STOP -p dev.ixyz.questx11
export CLASSPATH=$(/system/bin/pm path dev.ixyz.questx11 | cut -d: -f2)
```

To stop the X server itself, which keeps running after the window closes:

```sh
pkill -f termux-x11
```

## Logs

Run the server with debug output and send it to a file, because it gets long:

```sh
TERMUX_X11_DEBUG=1 termux-x11 :1 > ~/quest-x11.log 2>&1
```

Attach that file when you [open an issue](https://github.com/ixyzdev/quest-x11/issues/new/choose).

## Going back to the official app

```sh
pkg install termux-x11-nightly
```

This replaces the quest-x11 companion package. The `termux-x11` command then starts the official Termux:X11 app, which has no XR pointer mode.
