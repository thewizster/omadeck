# Omarchy plugin keys

**Status:** proposal, from [issue #2](https://github.com/thewizster/omadeck/issues/2). Not
scheduled; this doc is for agreeing the rules before any code.

## Why

Omarchy 4 runs much of the desktop as plugins inside `omarchy-shell`, and many plugins expose
handlers that can be called from outside: `omarchy-shell <target> <method> [args…]`. A key can
already run these as an ordinary `app` command, but only if the user knows the plugin's target
and method names, and the deck can't show anything a plugin reports (a VPN's status, say).

The goal is to make plugin actions easy to find and, later, to show plugin state on a key,
**without letting a plugin's files make omadeck run anything the plugin couldn't already do.**

## Threat model

A plugin the user has enabled already runs its own code inside the shell, as the user. So its
handlers are its own code, and calling them grants it nothing new. What omadeck must not do is
let files from a plugin's folder, or a plugin update, turn into **other** programs running on
the user's account, run through a shell, or run without the user choosing them.

| Who writes it | What they could try | What stops it |
|---|---|---|
| A plugin's own folder (`omadeck.toml`) | Run another program, or a shell line | Descriptors hold method names only, never commands (rules 1, 3) |
| | Call a different plugin's handlers | A plugin's descriptor can only target its own id (rule 2) |
| | Change after the user picked an action (plugin updates are `git fetch`) | Nothing to approve: whatever it changes to, it can still only call its own plugin's methods |
| | Smuggle text into arguments (`; rm …`, `$(…)`, `..`) | Calls are argument lists, never a shell; names and ids are checked (rules 1, 3, 4) |
| | Flood or hang the daemon through live output | Size cap, timeout, no overlapping calls (rule 7) |
| | Point at files outside its folder | Descriptors take no file paths in v1 (rule 8) |
| The shell's plugin list | A plugin id with shell characters in it | ids are checked against Omarchy's own rule (rule 4) |
| The user (`~/.config/omadeck/plugins/`) | Anything | Trusted, like their own keys; still argument lists only |
| omadeck (bundled descriptors) | Anything | Reviewed and tested with the release |

Out of scope: a malicious plugin itself. It can already do anything the user can, with or
without omadeck. Defending against it is Omarchy's catalog's job; omadeck's job is not to make
it worse.

## Rules

1. **No shell, ever.** omadeck builds every plugin call as an argument list and runs
   `omarchy-shell` directly: `["omarchy-shell", target, method, args…]`. Characters like `;`, `|`
   or `$(…)` in any field are just text.
2. **A plugin's descriptor targets only its own plugin.** In a descriptor from a plugin's own
   folder, the target is always that plugin's id; there is no field to change it. Plugins whose
   IPC target differs from their id (the image picker: id `omarchy.image-picker`, target
   `image-selector`) can only be described by the user or by omadeck.
3. **Descriptors hold names, never commands.** An action names a `method` and optional `args`;
   a descriptor with a `command` field is refused with a message, not half-loaded.
4. **Everything is checked before use.** Plugin ids must match Omarchy's own rule
   (`^[A-Za-z0-9][A-Za-z0-9._-]*$`, no `..`), checked by omadeck itself rather than trusted from
   the plugin list. Targets, methods and args: at most 64 characters, letters, digits, `.`, `_`
   and `-` only, at most 4 args.
5. **Only enabled plugins are offered.** The picker lists plugins `omarchy plugin list --json`
   reports as enabled. A key for a plugin that's since been disabled or removed shows a dimmed
   "missing" face and does nothing.
6. **Keys store the call, not a command line.** Choosing a plugin action writes a key of a new
   type:

   ```toml
   [[key]]
   label = "VPN on"
   [key.action]
   type = "plugin"
   plugin = "io.github.grichard99.omaproton-vpn"
   method = "connect"
   ```

   The editor shows exactly this in words ("Calls connect on OmaProton VPN"). Versions from
   0.3.0 on load an unknown key type as a no-op and keep it as written, so older versions are
   safe with these configs.
7. **Plugin output is display data only.** Calls run with a 2 s timeout (the process is killed
   after it), at most 4 KiB of output is read, and only the first line, or a small JSON object
   (`text`, `state`), is used. It's drawn on the key, never run, and never logged. `on_match` is a
   plain "starts with" test.
8. **No file paths from plugins in v1.** Icons are glyphs; no images from a plugin's folder.
9. **The user's own commands are untouched.** App and Run script keys keep working as now,
   because the user wrote them.

## Steps

Each step is useful on its own and can ship in any release.

1. **A ✓/✗ flash for key presses** (generic): briefly mark a key when its command fails or, for
   calls omadeck waits on, succeeds. Plugin calls and scripts report an exit code; launched apps
   (through `uwsm-app`) don't, so they only flash when they can't start. This answers "did it
   run?" for every key, plugin or not.
2. **"Open plugin" in the key picker** (issue #2's Tier 1): one entry per enabled plugin with a
   UI, writing a `plugin` key that calls `shell toggle <id> {}`. Needs no descriptors.
3. **Plugin actions from descriptors** (rules 1–6): TOML files listing a plugin's actions as
   method names, looked up by plugin id, first match wins:
   1. `~/.config/omadeck/plugins/<id>.toml` (the user's),
   2. `~/.config/omarchy/plugins/<id>/omadeck.toml` (the plugin's own, rule 2 applies),
   3. bundled with omadeck.

   ```toml
   schema = 1

   [[action]]
   label = "VPN on"
   method = "connect"

   [[action]]
   label = "VPN off"
   method = "disconnect"
   ```
4. **Live keys** (roadmap): a key that runs something every few seconds and shows the result.
   The generic kind runs the user's own command; the plugin kind calls a descriptor's `[[info]]`
   method. Only keys on the page currently shown are polled; the interval is at least 1 s
   (default 5 s); keys with the same call share one run; a call never overlaps itself; and if
   `omarchy-shell shell ping` fails, plugin keys show an "offline" face instead of polling.

## How (sketch)

- **Core** (`omadeck-core`): a `plugins` module that parses descriptors into checked structs
  (`PluginId`, `Method`, `Arg`, each only constructible through its check), finds them in the
  three places, and builds the argument list for a call. No GTK, no processes: pure and tested.
- **Daemon:** a `plugin` action runs `omarchy-shell` directly (not through `uwsm-app`, since
  it's a short IPC call, not an app) with the timeout and output cap of rule 7.
- **App:** a Plugins section in the key picker, fed by `omarchy plugin list --json` and the
  descriptors. Runs the same command runner abstraction as the bar widget, so tests don't need
  a shell.

## Tests

Written before the code, per `docs/TESTING.md`. Hostile input first:

| Test | Rule |
|------|------|
| a descriptor with a `command` field is refused, with a message naming the file | 3 |
| shell characters (`;`, `|`, `$(…)`, backticks, quotes, newlines) in a method, arg or label: refused, or kept as plain text in one argument | 1, 4 |
| a plugin's descriptor can't name another target; the call always uses its own id | 2 |
| ids failing Omarchy's rule (`../x`, `-x`, `a b`, empty, 65+ characters) are skipped | 4 |
| the argument list for a call is exactly `omarchy-shell <id> <method> <args…>` | 1 |
| lookup order: the user's file wins over the plugin's, which wins over the bundled one | 3 |
| only enabled plugins are offered (fixture copied from real `omarchy plugin list --json`) | 5 |
| a `plugin` key round-trips through save and load; 0.3.x loads it as a kept no-op | 6 |
| output over the cap is cut, a call past the timeout is killed (deadline, not sleep), and output never reaches the log | 7 |
| a descriptor with an icon path is loaded without it | 8 |
| JSON output: `text` and `state` used, anything else ignored, invalid JSON falls back to the first line | 7 |

## Manual checks

- The Plugins section lists only enabled plugins; disabling one in Omarchy dims its keys.
- "Open Weather" opens and closes the weather panel.
- With the OmaProton VPN plugin: VPN on and off work, and a live key turns from "Not protected"
  to "Protected" within the interval.
- A test plugin whose `omadeck.toml` contains a `command` or a shell line shows nothing
  from it and the app says why.
- A plugin update that changes its descriptor changes the picker after a refresh, and its
  existing keys still call only its own methods.

## Open questions

- Does rule 2 rule out plugins people care about? (How many popular plugins use an IPC target
  different from their id?)
- Is "starts with" enough for `on_match`, or do real plugins need "contains"?
- Should a descriptor be able to name a separate status method for actions that return nothing
  (Game Mode's `toggleMode`)?
- Should the user be able to hide actions from a bundled descriptor?

Credit: the plugin research and the descriptor idea come from issue #2.
