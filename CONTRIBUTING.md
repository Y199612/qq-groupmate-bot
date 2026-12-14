# Contributing

Thanks for your interest. This repository is a deployment package — Docker Compose configuration, a persona template, plugin tuning notes, and troubleshooting docs for running a human-like QQ group bot on top of [NapCatQQ](https://github.com/NapNeko/NapCatQQ) and [AstrBot](https://github.com/AstrBotDevs/AstrBot). It does not contain upstream code, so most useful contributions are documentation, configuration examples, and field reports.

## Good ways to contribute

- **Deployment reports**: note your OS, VPS specs, Docker version, and anything that differed from [docs/deployment.md](docs/deployment.md).
- **Troubleshooting entries**: if you hit a pitfall and fixed it, add it to [docs/troubleshooting.md](docs/troubleshooting.md) with the exact error message and the fix that worked.
- **Configuration examples**: sanitized `.env` examples, AstrBot provider setups, or plugin parameter sets that worked for you.
- **Persona templates**: alternative persona files under `persona/`, following the structure of `persona/persona-template.md`.
- **Docs fixes**: typos, broken links, outdated upstream instructions.

Bugs in NapCatQQ or AstrBot themselves belong in their own repositories, not here. If you are unsure where an issue belongs, open it here and say so.

## Ground rules

1. **Never commit secrets or personal data.** No API keys, QQ numbers, group numbers, server IPs, subscription links, or real chat logs. Replace them with placeholders like `123456789` or `sk-xxxx`. Pull requests containing real credentials will be closed and the credentials should be rotated immediately.
2. **Respect upstream licenses.** Do not vendor NapCatQQ or AstrBot code into this repository. Link to upstream instead.
3. **Keep it reproducible.** Configuration snippets should say which upstream version they were tested with.
4. **English for repository files.** Issues and pull requests may be in English or Chinese; committed documentation is in English so it stays searchable for everyone.

## Making a change

1. Fork the repository and create a branch.
2. Make your change. For documentation, preview the Markdown rendering if you can.
3. Open a pull request describing what changed and how you verified it (for example: "deployed on Debian 12, Docker 27.x, bot joined a test group and replied").

There is no build step and no test suite; this is configuration and documentation. A clear description of your test setup is worth more than a screenshot.

## Reporting problems

Open an issue with:

- What you were trying to do
- Your environment (OS, Docker version, NapCatQQ/AstrBot image tags)
- The exact error message, with secrets and QQ/group numbers removed
- What you already tried

Account risk (QQ risk flags, restrictions, bans) is a known hazard of unofficial-protocol bots and is documented in the README; reports of *new* risk patterns with dates and triggers are still useful.
