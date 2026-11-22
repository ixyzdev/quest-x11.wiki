quest-x11 is [Termux:X11](https://github.com/termux/termux-x11) for Meta Quest headsets. It adds an **XR pointer** touch mode, so the controller ray drives the mouse of a Linux desktop running in Termux inside the headset.

quest-x11 is not an official Termux project. Report its bugs in [this repository's issues](https://github.com/ixyzdev/quest-x11/issues), not to Termux.

## Pages

| Page | Read it to |
|---|---|
| [[Install and use on Quest]] | Put Termux, quest-x11 and a desktop on the headset, and switch to the XR pointer. |
| [[Build from source]] | Build the APKs and the companion package yourself. |
| [[Architecture]] | Learn how the Termux command, the X server and the Android app talk to each other. |
| [[CI, releases and the fork]] | See what each workflow does, how a version gets published and how the fork stays in sync with Termux:X11. |

## In one paragraph

Two pieces get installed. The **app** (`dev.ixyz.questx11`) shows the X display in a headset window and turns the controller ray into mouse input. The **companion package** (`quest-x11`, installed in Termux) provides the `termux-x11` command, which starts the X server inside Termux's process and hands the display over to the app. Both come from the same release and must stay paired, because the command refuses to load an app signed with a different key.

## Upstream documentation

Everything not specific to the Quest, such as starting sessions, proot and chroot, the preferences and the gestures, is covered in [Termux:X11's README](https://github.com/ixyzdev/quest-x11/blob/main/README.md). Where it writes the package `com.termux.x11`, use `dev.ixyz.questx11`.
