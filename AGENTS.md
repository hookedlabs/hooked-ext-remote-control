# AGENTS.md for Remote control

This repository is the `remote-control` extension of [hooked](https://github.com/hookedlabs/hooked). hooked installs it from git and loads it at runtime, with no rebuild and no restart. What it does for a user is in [README.md](README.md); this file is for whoever changes it.

<!-- common:start — the same block in every hookedlabs extension; change it everywhere at once -->
## Contributing

- **Never push to `main`.** Everything lands through a pull request.
- Write all code in English: identifiers, comments, commit messages.
- A PR body is a plain list of the user-visible changes, one line each. Leave out implementation
  details: the diff already shows them.

## Rules every extension follows

The contract (`extension.json`, `ctx`, `tools.cjs`, `settings.json`, `contributes`, declarative
views) is hooked's [docs/extensions.md](https://github.com/hookedlabs/hooked/blob/main/docs/extensions.md).
Read the part you touch before changing it.

- **Import only `node:` modules and the extension's own files.** hooked refuses any other import
  and installs no dependencies: a library is copied into the extension. `devDependencies` are for
  the tests only.
- **Server code reaches hooked through `ctx` only**, never by importing one of hooked's files.
- **The extension runs inside the hooked service**, with access to every session and to the disk.
  Keep background work cheap, and make `stop()` undo what `start()` did.
- **Loops that launch sessions or processes run only in the service** (`ctx.service`), never in a
  dev server next to it.
- **Never mutate `process.env`**: the sessions the service resumes would inherit it.
- Keep the extension's data in its own folder under `ctx.hookedDir`.
- A page is a declarative view (`desktop.view`). Native UI needs code in hooked's apps, which an
  extension cannot bring (see "Code that lives in hooked" below).
- **Settings keys never move** once released. `settings.json` declares them; hooked keeps their
  values on disk while the extension is off or uninstalled.
- **Tools are part of every session's prompt prefix.** A tool's name, description, schema and place
  (`after`), and the text of `instructions(settings)`, stay byte for byte the same: any change costs
  every session launched or resumed afterwards one re-cache. Change them only on purpose, and say so
  in the PR.

## Check and release

```bash
npm test                                  # the tests
HOOKED_CHECKOUT=../hooked npm run check   # loads the extension into a real hooked
```

`HOOKED_CHECKOUT` is a clone of hookedlabs/hooked with `npm ci` done; the check only uses temporary
folders. Where the tests drive hooked's own modules, `npm test` needs it too: the README's Develop
section gives the exact commands. CI runs both on every pull request, and every Monday against hooked's `main`: a red Monday
run means hooked changed under the extension.

A release is a tag `vX.Y.Z` on `main`, with the same `version` in `extension.json`. hooked installs
the newest tag that is not a pre-release (`v2.0.0-rc.1` is one).
<!-- common:end -->

## Code that lives in hooked

- Hiding the daemons' sessions, with the extension on or off: they run with `HOOKED_RC=1`,
  `hook.cjs` copies it into an `rc` flag on every event, and the core's session list drops them.
- The settings section of the apps (`desktop/src/view/settings.rs`, `desktop/src/pages.rs`, and
  hookedlabs/hooked-android).

## Rules and traps

- **Detached daemons.** Each runs `claude remote-control` (the subcommand, not the
  `--remote-control` flag) in a login shell (`-l -i -c`, for the user's PATH) inside a `while true`
  loop that relaunches it when it exits, in its own process group, and outlives hooked.
  `rc-daemons.json` (in `HOOKED_DIR`) records their PIDs, so the next start recognizes them instead
  of doubling them.
- **Reconcile, no poll.** On start (service only) and on every settings write that touches
  `remoteControlProjects` (`settings:changed`): start what is missing, kill what is no longer
  wanted. A path that is no longer a directory is skipped.
- **Switching the extension off kills the daemons** (`stop()` reads the switch). A reload of the
  extension does not: its new instance finds them in the PID file.
- **Claude account only** (`"requiresCapability": "account"`): the settings section is hidden when
  no provider uses the Claude account.
- The settings key `remoteControlProjects` never moved: the apps edit it natively.
- API: `GET /api/remote-control` → `{ projects: [{ project, name, exists, running, pid }] }`.
