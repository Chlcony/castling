# Castling

*In chess, castling is the one move where two pieces swap places and the king
relocates.*

Castling is an **unofficial** patch for [Vorssaint](https://github.com/vorssaint/vorssaint-utils)
that adds two things to its Displays section:

- **Saved display arrangements.** A strip of to-scale thumbnails, one per saved
  layout. Click one to move your screens back into it. Click the edit pill to
  save the current layout or delete one.
- **A main-display star** beside every display. Click a hollow star to make
  that display main without moving any screen, the same setting as System
  Settings › Displays › *Use as: Main display*.

The two are independent: applying an arrangement never changes your main
display, and starring a display never changes the arrangement.

<p align="center">
  <img src="docs/images/menu-bar-panel.png" width="340" alt="Vorssaint's Displays section in the menu bar panel with Castling: a strip of saved arrangement thumbnails, a filled star on the main display and a hollow star on a Sidecar display">
  <img src="docs/images/dynamic-island.png" width="472" alt="The same Displays section inside Vorssaint's Dynamic Island, in dark appearance">
</p>

Castling is not affiliated with or endorsed by Vorssaint. See [NOTICE.md](NOTICE.md).

> [!IMPORTANT]
> **Vorssaint's update banner offers a new version only once Castling supports
> it.** That is usually soon after its release, but it can take days when the
> patch needs porting. Click **Update** and Castling rebuilds the patched app.
> If you need an upstream fix right away, `~/castling/uninstall` brings back
> the official app.

## Compatibility

<!-- compat:start -->
| Vorssaint | Status |
|---|---|
| 3.4.6 | supported |
| 3.4.5 | supported |
| 3.4.4 | supported |
| 3.4.3 | supported |
| 3.4.2 | supported |
| 3.4.2-beta.2 | supported |
| 3.4.2-beta.1 | supported |
| 3.4.1 | supported |
<!-- compat:end -->

Any other version: `./install` tells you it isn't supported and changes
nothing.

**Betas** are opt-in. Turn on *Receive beta updates* in Vorssaint's settings
and its banner offers a beta once Castling supports it; otherwise you stay on
stable releases. To install a beta from Terminal, name it, e.g.
`~/castling/install 3.4.2-beta.1`.

## Install

You need macOS 14 or newer on an Apple Silicon Mac. Castling builds Vorssaint
on your own Mac; nothing prebuilt is downloaded from this repository.

Paste this into Terminal:

```sh
git clone https://github.com/Chlcony/castling.git ~/castling && ~/castling/install
```

If macOS offers to install the command line developer tools, accept, wait for
them to finish, and paste the line again.

`install` builds the version of Vorssaint you already have (or the newest
supported one if you have none), or a specific one with `~/castling/install 3.4.1`. It:

1. checks that Vorssaint's source matches the exact commit this patch was
   reviewed against, and stops if it doesn't;
2. applies the patch, runs its tests, builds, and self-tests the result;
3. backs up your current app to `~/Library/Application Support/castling/backups/`
   (keeping the three newest) and puts it back if anything fails;
4. keeps all your Vorssaint settings;
5. explains the one permissions step below.

It never uses `sudo`. A build takes a few minutes.

### Permissions, once

The app you build is signed on your Mac, not by Vorssaint's maintainer, so macOS
treats it as a new app. Permissions you gave the official app still *look*
granted in System Settings but no longer apply. `install` offers to clear them;
then grant Accessibility and Screen & System Audio Recording again. Later
updates keep them.

## Update

When Castling supports a new Vorssaint release, Vorssaint's own update banner
offers it. Click **Update**: Castling rebuilds the patched app in the
background, which takes a few minutes, and Vorssaint restarts as the new
version. You can also update from Terminal, naming the version:

```sh
~/castling/install 3.4.2
```

## Undo an update

Every install backs up the app it replaces, keeping the three newest. To put
one back, which takes seconds and needs no network:

```sh
~/castling/install --restore
```

## Try a build next to your main app

```sh
~/castling/install --separate
```

builds *Vorssaint (Developer)*, Vorssaint's own developer variant, beside your
main app without touching it. It has its own settings and permissions, and
Vorssaint doesn't check for updates in developer builds. Quit your main
Vorssaint while you use it. Name a version or a candidate the usual way, e.g.
`~/castling/install --separate 3.4.2 --candidate 12`.

## Go back to the official app

```sh
~/castling/uninstall
```

This downloads the official, maintainer-signed Vorssaint of the same version
from Vorssaint's own releases, verifies its signature and installs it. Your
settings are kept.

## Contributing

Castling isn't accepting code contributions at the moment, but suggestions are
welcome: [open an issue](https://github.com/Chlcony/castling/issues) to report a
problem or propose an idea.

## License

[GPL-3.0-or-later](LICENSE), because the patch is derived from Vorssaint, which
is GPL-3.0-or-later.
