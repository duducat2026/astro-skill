# 星盘大师 Astro Master — Agent Skill

Natal chart casting, planet/house/aspect readings, daily/weekly/monthly/yearly horoscopes, sign compatibility and lucky numbers — 14 astrology capabilities backed by the Astro Master open API.

- Format: **Agent Skills** (SKILL.md + supporting files) — compatible with **OpenClaw / ClawHub / Claude Skills / skills.sh**.
- Requires your own API key (BYOK): set `ASTRO_API_KEY`. Get one at https://astro.jiuchongju.com
- Homepage: https://astro.jiuchongju.com  |  API: https://api.astro.jiuchongju.com

## Directory

```
astro-skill/
├── SKILL.md          # skill contract + routing rules + render templates
├── config.json       # API config (key placeholder ${ASTRO_API_KEY})
├── astro_client.py   # standalone Python client (401/429/503 handling)
├── requirements.txt  # requests
└── README.md         # usage guide
```

## Install (ClawHub)

```bash
npx clawhub skill publish ./astro-skill
```

## License
MIT
