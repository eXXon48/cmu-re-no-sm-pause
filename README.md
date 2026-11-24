# No SM pause

`cmu-re-no-sm-pause` · Revised Store package · Mazda CMU150, firmware 74.00.324A

The boot script waits one second before it starts the service manager, only to give the logger a head start. This removes the pause.

## Why

`/usr/bin/autostart` sleeps one second before it starts the service manager, only to give the logger a head start. The test-mode branches of the same script start the service manager without that pause.

## What it changes

| File | How | Why |
|---|---|---|
| `/usr/bin/autostart` | 3way | comments out the 'sleep 1' before the service manager starts; the pause only gave the logger a head start, and the test-mode branches of the same script already start the service manager without it |

`xml-node` edits address single nodes by XPath; `3way` edits are small diffs against the stock file. The Store merges them with every other installed package, refuses a real clash, and takes them back out on uninstall. No stock file is replaced as a whole.

## Install and uninstall

Install from the Revised Store app on the unit, then restart. Uninstall the same way: after the restart the unit behaves as stock again.

Safety: every change is recorded in the Store's vanilla index, so the boot-loop tripwire reverts it on its own if the unit fails to boot several times in a row. No package edits the boot script above the tripwire line.

## Requires

- `cmu-re-store (>= 0.13.4)`

## Part of

- `cmu-re-speedup-boot`

## Develop

```sh
sh test/run.sh                                  # manifest and payload checks
sh tools/mkpkg.sh <version> <rvp-pack> out.rvp   # build the .rvp
```

Releases: a `dev/vN` tag on `develop` gives a dev prerelease, a `vN` tag on `main` a release; CI packs the `.rvp` and attaches it to the GitHub release.
