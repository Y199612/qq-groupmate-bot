# qq-groupmate-bot

**Status: v0.1.0, newly published (December 2026).** This is a sanitized copy of a configuration that runs a real QQ group bot in production; it is early, small, and has no user base to speak of yet. Contributions and deployment reports are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md). Security notes are in [SECURITY.md](SECURITY.md).

A one-click deployment package for a human-like QQ group bot: drop an AI into a QQ group and let it chat like a real group member — it joins conversations without being @-mentioned, breaks awkward silences with new topics, gives regulars fixed nicknames and brings up old stories, occasionally sends voice messages, steals stickers from group members to fight back with them, and can generate and understand images.

## What this is, and what it is not

- The two core components are upstream open-source projects. This repository does **not** contain or redistribute their code; it only provides deployment configuration, persona tuning, and integration experience:
  - [NapCatQQ](https://github.com/NapNeko/NapCatQQ): the QQ protocol endpoint, handling QQ login and message send/receive. Its license is the mixed/restricted redistribution license in its repository (GitHub detects it as Other/NOASSERTION): developing on top of its code without the author's authorization and commercial use are prohibited. Read its LICENSE before use.
  - [AstrBot](https://github.com/AstrBotDevs/AstrBot): the chatbot framework, handling dialogue logic, personas, and plugins. Licensed under AGPL-3.0.
- This repository's own parts: docker-compose deployment configuration, persona template, plugin parameter tuning, free model/voice/image-generation integration recipes, and troubleshooting notes. Licensed under MIT (see LICENSE), covering only this configuration and documentation.

## Features

- Human-like group chat: joins in without being @-mentioned, stays "present" for 900 seconds, a secretary model decides whether to interject
- Silence breaker: if the group is quiet for 20 minutes, it proactively starts a topic
- Long-term memory: remembers what group members said and brings up old stories; gives regulars fixed nicknames
- Voice messages: 25% chance normally; when someone questions whether it is a bot, 80% chance to send a voice message as proof
- Stickers: automatically collects stickers posted by group members and retrieves them semantically for sticker battles
- Image generation: say "draw a ..." in the group and it generates an image
- Image understanding: send an image and it can see what's in it and respond
- Allowlist: only replies in designated groups and private chats, stays silent elsewhere

## Architecture

```
QQ group messages
   │
   ▼
NapCat container (QQ protocol endpoint, OneBot protocol)
   │  WebSocket
   ▼
AstrBot container (the brain: persona / plugins / memory)
   ├── LLM API (any OpenAI-compatible endpoint)
   ├── Embedding (local Ollama bge-m3, for long-term memory and sticker retrieval)
   ├── Text-to-speech (MiMo voice cloning, replaceable)
   └── Image generation (Pollinations free API, replaceable)
```

## Quick start

1. Prepare a VPS (2 cores / 4 GB minimum, 3 cores / 8 GB recommended), a spare QQ account, and an LLM API key (any OpenAI-compatible endpoint).
2. Copy `.env.example` to `.env` and fill in the variables.
3. Run `docker compose up -d` to start both containers.
4. Open the NapCat WebUI and scan the QR code with the spare QQ account to log in.
5. Open the AstrBot WebUI, configure the model, import the persona, install plugins, and set the allowlist.

See [docs/deployment.md](docs/deployment.md) for detailed steps, [persona/persona-template.md](persona/persona-template.md) for the persona, and [docs/troubleshooting.md](docs/troubleshooting.md) for real-world pitfalls.

## Configuration

All sensitive variables go in `.env`. Never commit real keys, QQ numbers, or group numbers to any repository. `.env.example` is a placeholder template. WebUI ports bind to 127.0.0.1 only by default; use an SSH tunnel for remote access instead of exposing them to the public internet.

## Upstream credits and licenses

- NapCatQQ: https://github.com/NapNeko/NapCatQQ — mixed/restricted redistribution license; its repository LICENSE prevails. This package does not bundle its code; users pull the image themselves.
- AstrBot: https://github.com/AstrBotDevs/AstrBot — AGPL-3.0. If you modify AstrBot and provide it as a network service, AGPL-3.0 requires you to offer users the modified source.
- Plugins (AngelHeart, LivingMemory, sticker manager, MiMo voice, etc.) remain under their own repositories' licenses.

## Disclaimer

- A QQ bot uses an unofficial protocol. **The account may be risk-flagged, restricted, or even banned.** Use a spare account; you bear the consequences.
- Availability and cost of third-party model, voice, and image APIs are for users to verify themselves.
- This project is for learning and exchange only. Comply with local laws and QQ platform rules; do not use it for harassment, spam, or marketing.
