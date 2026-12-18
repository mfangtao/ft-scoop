# ft-scoop

[Scoop](https://scoop.sh) bucket for the [FT language](https://github.com/mfangtao/ft-lang).

## Install

```powershell
scoop bucket add ft https://github.com/mfangtao/ft-scoop
scoop install ft-lang
ft --help
```

Requires Python 3.11+ (`scoop install python` if needed).

## Upgrade

```powershell
scoop update ft-lang
```

## Release automation

This bucket is bumped automatically when a new [ft-lang release](https://github.com/mfangtao/ft-lang/releases) is published: the **Bump taps** workflow in [`mfangtao/ft-lang`](https://github.com/mfangtao/ft-lang) (`.github/workflows/bump-taps.yml`) runs `scripts/bump_taps.py`, which rewrites `bucket/ft-lang.json` (version, url, hash) and commits here.

That workflow needs the `TAP_TOKEN` secret — a PAT with `contents: write` on this repo. The default `GITHUB_TOKEN` only covers `ft-lang` and **cannot** push cross-repo, so without `TAP_TOKEN` the workflow warns and skips. See `.github/workflows/bump-taps.yml` in ft-lang for setup steps.

To bump manually instead (from a ft-lang checkout):

```powershell
python scripts/bump_taps.py v1.4.1 --scoop-dir ..\ft-scoop
git -C ..\ft-scoop push
```
