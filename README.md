# CHAMP Scoop bucket

[![Tests](https://github.com/thirawat27/scoop-bucket/actions/workflows/ci.yml/badge.svg)](https://github.com/thirawat27/scoop-bucket/actions/workflows/ci.yml) [![Excavator](https://github.com/thirawat27/scoop-bucket/actions/workflows/excavator.yml/badge.svg)](https://github.com/thirawat27/scoop-bucket/actions/workflows/excavator.yml)

[Scoop](https://scoop.sh) bucket for [CHAMP](https://github.com/thirawat27/CHAMP), a local PHP web
development stack (Caddy, PHP-FPM, MySQL or PostgreSQL, phpMyAdmin or Adminer).

## Install

```powershell
scoop bucket add champ https://github.com/thirawat27/scoop-bucket
scoop install champ/champ
```

Update with `scoop update champ`. CHAMP's data (runtimes, settings, databases, projects) lives in
Scoop's persist folder, so updates and reinstalls keep it.

The manifest follows new CHAMP releases by itself: the Excavator workflow checks every four hours
and commits the new version and hash.
