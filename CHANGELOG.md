# Changelog

All notable changes to omadeck are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project uses
[Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.3.2] - 2026-12-23

### Added
- Prebuilt tarballs for ARM (`omadeck-X.Y.Z-aarch64-linux.tar.gz`), for Apple Silicon with
  Asahi and other Arch Linux ARM machines. The x86_64 tarball is unchanged, and `SHA256SUMS`
  now lists both, so check a download with `sha256sum -c --ignore-missing SHA256SUMS`.
- The Stream Deck + is now tested: keys work (thanks to a hardware report on Apple Silicon,
  #3). Its dials and touch strip are still unsupported.
- README: what to do when the deck isn't found after using StreamController (replug it once
  StreamController is quit), from the same report.

## [0.3.1] - 2026-11-09

### Fixed
- Workspace keys went to the wrong place on Omarchy 4.5 and later with more than one monitor.
  Omarchy now gives each monitor its own workspaces 1–10, and a `workspace 3` key went to
  Hyprland's workspace 3, which belongs to the first monitor. Numbered workspace keys
  (`workspace`, `movetoworkspace`, `movetoworkspacesilent`, 1–10) now use Omarchy's own
  helpers, so they do what <kbd>Super</kbd>+<kbd>3</kbd> does, and fall back to the plain
  dispatcher on older Omarchy and plain Hyprland. Existing configs need no changes.

## [0.3.0] - 2026-10-29

### Added
- Release actions: a key can do something when you let go of it as well as when you press it
  (`[key.on_release]`, or "When released" in the app). Hold a key to dictate with voxtype and
  let go to stop, for push-to-talk to your AI agent. A key still held when the deck is
  unplugged or the daemon stops is let go then, so nothing gets stuck on.
- `omadeckd press KEY` runs a key's release action straight after its press, like a tap.
- An omadeck icon for the Omarchy bar: it shows whether your Stream Deck is connected and
  which page it's on, and opens omadeck when clicked. The app asks once, on first run, whether
  to add it, and "Show in Omarchy bar" in its settings turns it on and off.
- `omadeckd status` prints the deck's state as Waybar-style JSON; `--follow` keeps printing
  as it changes.

### Changed
- omadeck's AUR packages no longer require `pipewire`. Sound keys play with `pw-play` from
  `pipewire-audio` (now an optional dependency, already installed on Omarchy), and fall back
  to `paplay` or `aplay`.

### Fixed
- With no udev rule, "found Stream Deck but could not open it" was logged every 2 seconds,
  about 43,000 lines a day. It's now logged once, and the app's title bar and the bar
  widget say the deck can't be opened.
- A Launch app key whose program isn't installed (a typo, or a missing desktop entry) did
  nothing and said nothing. It now says the program isn't installed or isn't on your PATH.
- A huge picture as an icon stalled the deck on every save. Pictures larger than 512 px are
  shrunk when imported, and saving no longer makes the daemon decode unchanged icons again.
- Pasting a very long label froze the app and stalled the deck. Labels are fitted quickly at
  any length, and normal labels look exactly as before.
- Restarting the service while holding a key no longer leaves its release action undone.
- A config from a newer omadeck no longer blanks the deck. A key whose action type this
  version doesn't know is drawn as usual, says it needs a newer omadeck when pressed, and is
  kept as written. Settings this version doesn't know are no longer dropped when the app
  saves.
- A stalled Hyprland could freeze the deck: Hyprland actions waited on `hyprctl` with no time
  limit, on the same loop that reads the keys. They now run in order on their own thread, and
  `hyprctl` gets two seconds to answer. Thanks to
  [@nishantpillai5](https://github.com/nishantpillai5) for spotting this.
- A configurator window that stopped reading could hold up the deck, and once dropped it was
  never told, so it stayed silently disconnected. Each window now has its own writer; one that
  falls far behind is disconnected cleanly and reconnects. Also spotted by
  [@nishantpillai5](https://github.com/nishantpillai5).

## [0.2.0] - 2026-10-18

### Added
- Pages and folders. Extra pages live in `[[page]]` tables (top-level keys stay the Home page),
  with two new actions: `page` opens a page by name and `back` returns to the previous one.
  The configurator gets a page switcher (new, rename, delete), and "New page" on a key builds a
  folder with a Back key in place. The deck follows the page you're editing, and the app
  follows page changes made on the deck.
- `omadeckd press KEY [PAGE]` and `omadeckd snapshot FILE [PAGE]` take an optional page.
- Undo for deleting a page or clearing a key, and backups of `config.toml` in
  `~/.local/state/omadeck/backups` each time the app opens and before a page is deleted
  (the newest 20 are kept).
- The app warns when a page has no Back key, so the deck would get stuck on it, and offers to
  add one.

### Fixed
- A colour value with a non-ASCII character (in the config or the Omarchy theme) crashed the
  daemon, and systemd restarted it into the same crash.
- Websites, scripts and terminals opened from the deck ran inside the omadeckd service, so
  restarting or upgrading it closed them. They now get their own scope (via `uwsm-app`, or
  `systemd-run --scope` without it), like launched apps.
- The configurator now picks up edits made to `config.toml` while it's open instead of
  overwriting them on its next save.
- A config the configurator can't parse is no longer renamed to `config.toml.broken` and
  replaced with an empty one. The app shows the error and won't save until the file is fixed.
- A site icon or file chosen for a key no longer lands on another page's key if you switch
  pages before it finishes.
- Changing the system font (`omarchy font set`) now updates key labels without a restart, and
  icon glyphs no longer vanish when the new font has no Nerd Font symbols.
- Live reload keeps working after the config folder is deleted and recreated, and with a
  symlinked `config.toml`. Saving from the configurator keeps the symlink.

## [0.1.0] - 2026-10-02

The first public release.

### Added
- `omadeckd`, a small Rust daemon (systemd user service) that drives the Stream Deck:
  hotplug, live config reload, and a last-good-config fallback when a hand edit has a typo.
- `omadeck`, a GTK4/libadwaita configurator: click a key to edit it, drag to rearrange,
  press a physical key to jump to it, test any action with ▶.
- Five action types: launch app (via `uwsm-app`), run script (optionally in a terminal),
  play sound (PipeWire), open website, and Hyprland dispatchers (Lua or classic syntax).
- Key faces with images (PNG/JPEG/SVG/WebP/…), app icons from your icon theme,
  site favicons, or Nerd Font glyphs; labels in your Omarchy font.
- Omarchy theme integration: key colours follow the active theme and repaint on
  `omarchy theme set`.
- First-run starter layout exercising every action type.
- CLI: `omadeckd list`, `omadeckd press N`, `omadeckd snapshot FILE.png`.
- Installer, udev rule, desktop entry, AUR packages (`omadeck`, `omadeck-bin`) and a project website.

[Unreleased]: https://github.com/thewizster/omadeck/compare/v0.3.2...HEAD
[0.3.2]: https://github.com/thewizster/omadeck/compare/v0.3.1...v0.3.2
[0.3.1]: https://github.com/thewizster/omadeck/compare/v0.3.0...v0.3.1
[0.3.0]: https://github.com/thewizster/omadeck/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/thewizster/omadeck/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/thewizster/omadeck/releases/tag/v0.1.0
