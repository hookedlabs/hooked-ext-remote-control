# Remote control for hooked

A [hooked](https://github.com/hookedlabs/hooked) extension. Install it from the Store tab of the
Extensions page, or with Install from git and `https://github.com/hookedlabs/hooked-ext-remote-control`.

Keeps a `claude remote-control` server (the subcommand, not the `--remote-control` flag) running
for each project of `remoteControlProjects`, so each shows up as a launchable environment in the
Claude app (claude.ai/code, mobile).

- Add projects in Settings → Extensions → Remote control; hooked starts or stops a server for
  each as the list changes, and restarts it when it exits. The servers keep running across hooked
  restarts.
- Switching the extension off stops them.
- Their sessions stay out of hooked's session list.
- Needs a provider that uses the Claude account.

Contributing: see [AGENTS.md](AGENTS.md).

## Develop

```bash
npm ci && npm test                        # the tests (vitest)
HOOKED_CHECKOUT=../hooked npm run check   # loads the extension into a real hooked
```

## Versions

A release is a tag `vX.Y.Z` on `main`, with the same version in `extension.json`.
