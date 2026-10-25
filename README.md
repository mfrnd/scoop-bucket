# scoop-bucket

Personal [Scoop](https://scoop.sh) bucket for my applications.

## Install

```powershell
scoop bucket add mfrnd https://github.com/mfrnd/scoop-bucket
scoop install <app>
```

Update everything later with `scoop update *`. Manifests are kept current
automatically by the daily [Excavator](.github/workflows/excavator.yml)
workflow, which tracks each app's latest release.

## Apps

### [sourcegit](https://github.com/mfrnd/sourcegit)

Personal fork of the SourceGit Git GUI, adding an optional Sourcetree-style
"uncommitted changes" row at the top of the history graph.

```powershell
scoop install sourcegit
```

### [keepass-plugin-keepassgate](https://github.com/mfrnd/KeePassGate)

KeePassGate, a KeePass 2.x plugin serving a narrow, revocable, audited API over mutual TLS, so that
automation and AI agents can each be given a slice of a database. It goes into the KeePass that
Scoop installs (`extras/keepass`, added as a dependency), in `Plugins\KeePassGate`. Close KeePass
first, and start it again to load the plugin.

```powershell
scoop bucket add extras
scoop install keepass-plugin-keepassgate
```

The client, PyKeePassGate, is on PyPI: `uv tool install pykeepassgate`.

## Adding an app

Drop a `bucket/<app>.json` manifest (with `checkver` + `autoupdate` pointing at
the app's GitHub releases) and add a short section for it above. Excavator picks
it up and keeps it updated automatically.
