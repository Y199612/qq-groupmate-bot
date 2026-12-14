# Security Policy

## Scope

This repository contains deployment configuration and documentation only — a Docker Compose file, an `.env` template, a persona template, and guides. It does not ship NapCatQQ or AstrBot code; vulnerabilities in those projects should be reported to their own maintainers:

- NapCatQQ: https://github.com/NapNeko/NapCatQQ
- AstrBot: https://github.com/AstrBotDevs/AstrBot

Security issues *in this package* include things like: unsafe defaults in `docker-compose.yml`, instructions that expose WebUI ports to the public internet, templates that encourage committing secrets, or documentation that leaks credentials.

## Reporting a vulnerability

Please do not open a public issue for a security problem. Instead, use GitHub's private vulnerability reporting on this repository (Security tab → "Report a vulnerability") if it is enabled, or open a minimal issue asking the maintainer to make contact, without including exploit details or anyone's credentials.

If you find a real API key, QQ number, or other credential committed anywhere in this repository's history, report it the same way and do not quote the secret itself.

## Hardening guidance for deployers

- Keep all real values in `.env`; never commit it. `.gitignore` already excludes it — verify before your first push.
- WebUI ports bind to `127.0.0.1` by default. Keep it that way and use an SSH tunnel for remote access. Exposing the NapCat or AstrBot WebUI to the public internet gives anyone who finds it control of your bot account.
- Use a spare QQ account, never your main one. Unofficial-protocol bots can be risk-flagged, restricted, or banned.
- Treat every third-party model, voice, and image API as untrusted with your data: group messages sent to those APIs leave your server. Tell your group members a bot is present.
- Rotate any API key that has ever appeared in a screenshot, log paste, or chat message.

## Supported versions

Only the latest commit on `main` is supported. There are no maintained release branches.
