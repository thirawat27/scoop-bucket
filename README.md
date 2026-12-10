# thirawat27 Scoop bucket

[![Tests](https://github.com/thirawat27/scoop-bucket/actions/workflows/ci.yml/badge.svg)](https://github.com/thirawat27/scoop-bucket/actions/workflows/ci.yml) [![Excavator](https://github.com/thirawat27/scoop-bucket/actions/workflows/excavator.yml/badge.svg)](https://github.com/thirawat27/scoop-bucket/actions/workflows/excavator.yml)

[Scoop](https://scoop.sh) bucket for apps and tools by [thirawat27](https://github.com/thirawat27).

## Add the bucket

```powershell
scoop bucket add thirawat27 https://github.com/thirawat27/scoop-bucket
```

## Apps

| App | Install | What it is |
| --- | --- | --- |
| [CHAMP](https://github.com/thirawat27/CHAMP) | `scoop install thirawat27/champ` | Local PHP web development stack (Caddy, PHP-FPM, MySQL or PostgreSQL). Its data lives in Scoop's persist folder, so updates and reinstalls keep it. |
| [QBNex](https://github.com/thirawat27/QBNex) | `scoop install thirawat27/qbnex` | QBasic and QB64 compatible compiler and toolchain written in Rust (`qb`, `qbnex`, formatter, language server, debug adapter, and the package manager `qbit`). |

Update with `scoop update <app>`, or `scoop update *` for everything.

If you added this bucket under another name before (for example `champ`), it keeps working.
Use that name in place of `thirawat27`.

## How apps stay current

Every manifest has `checkver` and `autoupdate`. The [Excavator](.github/workflows/excavator.yml)
workflow checks every four hours and commits each new version and hash, so new releases reach
Scoop without manual edits.

## Adding an app

1. Add `bucket/<app>.json`. Point it at a release asset whose name keeps the same pattern from
   version to version, and give it `checkver` (usually `"github": "<repo url>"`) and an
   `autoupdate` URL that uses `$version`.
2. Check it locally:
   `.\bin\checkver.ps1 <app>`, `.\bin\checkhashes.ps1 <app>`, and `scoop install .\bucket\<app>.json`.
3. Push. CI tests the manifest, and Excavator follows it from then on.
4. Add a row to the table above.
