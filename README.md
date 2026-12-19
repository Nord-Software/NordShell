# Nord Shell

Native desktop shell for NordOS.

## NordOS development

The active Shell source and tests live in
[`NordOS/desktop/NordShell`](https://github.com/serjykalstryke/NordOS/tree/main/desktop/NordShell). Make
NordOS desktop changes there. The standalone repository is retained
for the earlier source and workflow.

Use the [Forge development guide](https://github.com/serjykalstryke/NordOS/blob/main/docs/DEVELOPMENT.md) to prepare the workspace.
From the NordOS checkout, deploy from the current local sources and
launch the managed VM:

```sh
./forge deploy
./forge run --gallery
```

Shut down the managed desktop before deploying. Use
`./forge preview --gallery` for a disposable session instead. See the
[in-tree Shell README](https://github.com/serjykalstryke/NordOS/blob/main/desktop/NordShell/README.md)
for launch options and session behavior.

## Dashboard applications

The Dashboard opens from the mountain button. It refreshes the account through
`nord-user-api discover`. Changes to the system catalog revision or registrations
in Applications and Games trigger another query even if the Dashboard stays open
or the Dock is collapsed. The Shell only uses file events to request a refresh.
The User API validates the pointers and resolves `nord-user-api launch ID`.
Unavailable runtimes disable their tiles. The Dock and Dashboard share one
in-flight launch per registration. Documents and media are still previews.

## Dock windows

Nord Write is pinned by default. Its pin dims when the current account has no
usable registration. The pin uses registration `nord-write` for launch. Its
Wayland grouping hint is `org.nordos.write`. Other applications appear as
their windows open and disappear when the last one closes.

| Indicator | State |
|---|---|
| No mark | Closed |
| Filled dot | Starting or running in the background |
| Hollow dot | Minimized |
| Bar | Focused |
| Extra dot | More than one window |

Click to focus, minimize the focused window or restore it. Shift-click to cycle
through a group's windows. The Dashboard brings an existing Write window forward.
Version 5 of the private shell protocol uses per-window tokens on the trusted
Dock connection. Anonymous windows stay separate and closed tokens are retired.
The Shell falls back to the Write pin on a version 4 compositor.
