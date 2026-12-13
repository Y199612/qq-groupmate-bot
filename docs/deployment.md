# Deployment Guide

Get the human-like QQ group bot running from scratch. Expect 30–60 minutes, most of it spent configuring plugins and tuning the persona.

## 0. Prerequisites

- A VPS: 2 cores / 4 GB minimum, 3 cores / 8 GB recommended (don't skimp on RAM if you also run a local embedding model). Debian or Ubuntu both work.
- A spare QQ account: **do not use your main account** — unofficial protocol access carries risk-control and ban risk. Ideally age the spare account for a few days and join the target groups in advance.
- An LLM API: any OpenAI-compatible endpoint works. For group chat, pick a fast-responding model (under 5 seconds per reply); slow models are unusable in group chat. Free-quota or public-welfare endpoints are fine too — test speed and stability first.
- Docker and Docker Compose installed locally.

## 1. Start the containers

```bash
git clone <this repository's URL>
cd qq-groupmate-bot
cp .env.example .env
# Edit .env: fill in BOT_QQ, NAPCAT_WEBUI_TOKEN, etc.
docker compose up -d
docker compose ps
```

Two containers: `napcat` (QQ protocol endpoint) and `astrbot` (the brain), each limited to 1 core / 2 GB. Both WebUIs bind to 127.0.0.1 only; access them from your local machine via an SSH tunnel:

```bash
ssh -L 6099:127.0.0.1:6099 -L 6185:127.0.0.1:6185 user@your-vps
```

## 2. Log in the spare QQ account by QR code

Open `http://127.0.0.1:6099` in a browser for the NapCat WebUI (the token is what you set in `.env`) and scan to log in the spare account.

Notes:
- The fixed MAC is already set in the compose file; don't keep changing it — device-fingerprint changes easily trigger risk control.
- Keep the login IP as stable as possible; frequent IP changes or logins from elsewhere easily trigger verification or restrictions.
- After login, configure OneBot in NapCat: WebSocket client connecting to `ws://astrbot:6199` (container name within the same compose network), with the token you set in AstrBot.

## 3. Configure the model in AstrBot

Open `http://127.0.0.1:6185` for the AstrBot WebUI:

1. Add a provider: API base, key, model name. **The key field must be a list** (the easiest mistake when hand-editing config files; see troubleshooting).
2. Set the default provider and fallback order: don't leave the default empty, or it falls back to some unexpected provider.
3. If the model has reasoning/thinking, add `{"thinking": {"type": "disabled"}}` to the provider's `custom_extra_body` to turn it off; otherwise thinking content may be spliced into replies sent to the group.
4. Configure a separate vision model as the image-caption provider.
5. Import the persona: paste the contents of `persona/persona-template.md` into the persona's system_prompt and adapt it to your group's style.
6. Allowlist: only the target group numbers and your own private chat; no replies in other groups, to avoid chaos.

## 4. Plugin list and parameters

Install the following from the AstrBot plugin marketplace (names per the marketplace; check the author and last-update time before installing):

### AngelHeart (joining in / presence)
- Join in without @: on. A secretary model decides whether to interject; using the same main model as secretary is fine — the key is tuning the judgment threshold: too conservative and it never joins, too eager and it spams.
- Presence duration: 900 seconds.
- Debounce: 3 seconds (when members send several messages in a row, wait until they finish before replying).
- Reply cost / energy recovery: lower the cost and speed up recovery so it is more willing to join in; tune back if it spams.
- Wake name: set a dedicated name to call it by; calling the name always gets a reply.

### Proactive chat (silence breaker)
- Group silence trigger: proactively start a topic after 20 minutes of no messages.
- Add the target groups to the list and enable auto-trigger.

### LivingMemory (long-term memory)
- Needs an embedding service: local Ollama running `bge-m3` works and is free.
- **The config field name is `embedding_api_base`**; writing `api_base` has no effect — it keeps connecting to localhost, gets refused, and stores zero memories (a real pitfall we hit).
- Memories are written by reflection after a certain number of group-chat rounds (about 10); having no memories right after install is normal — they accumulate as you chat.

### Voice (MiMo voice-cloning style plugins)
- Normal probability: 25%. Too high feels like spam, too low and it has no presence.
- Questioned trigger: when someone asks "are you a bot / are you male or female" type keywords, 80% chance to send a voice message as proof — likely but not guaranteed; guaranteed would feel fake.
- Prepare a reference audio clip for voice cloning; match the voice to the persona's gender and age.

### Sticker manager
- Auto-collect: on. Stickers posted by group members are stored automatically, classified by a vision model, no manual review needed.
- Semantic-retrieval embedding: also bge-m3.
- The library starts empty and fills up as members post stickers; you can also install ready-made packs from the WebUI resource plaza.

### Image generation
- Use a free image API (e.g. Pollinations) or your own. Trigger words should cover mid-sentence phrasings like "draw / generate an image / draw a ...", not just sentence-initial commands.
- Note: free APIs change their moderation strictness and availability; if one stops working, just swap the endpoint.

## 5. Verification

Try these in the group, in order:
1. Call the wake name; check whether it replies and whether the opening looks human (no weird "#number" prefixes).
2. Don't @ it; chat a couple of lines in the group and see if it interjects.
3. Ask "are you a bot" and check the voice-message proof.
4. Ask it to draw an image.
5. Send an image and ask what's in it.
6. After a dozen or so rounds, mention something said earlier and see if it remembers.

## 6. Day-to-day maintenance

- Logs: `docker logs -f astrbot` / `docker logs -f napcat`.
- QQ logged out: go back to the NapCat WebUI and scan again. If it drops frequently, first check whether the login IP changed.
- Model endpoint down: swap the provider in AstrBot; persona and memory are unaffected.
- Backups: back up the `astrbot/data` and `napcat/config` directories regularly; personas and memories live there.
