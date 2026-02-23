# Zclaw mit ESP32 – KI Assistent im Test

🔗 Projektseite: [https://zclaw.dev/](https://zclaw.dev/)
🔗 GitHub Repository: [https://github.com/tnm/zclaw](https://github.com/tnm/zclaw)
🎥 YouTube Testvideo: [https://youtu.be/sHtjMhdK2EE](https://youtu.be/sHtjMhdK2EE)

---

## Kurzfazit

Schnell installiert, spannend zum Ausprobieren, Cron und einfache GPIO Aktionen funktionieren zuverlässig.
Für komplexe Automatisierung ist ein System wie Node-RED deutlich präziser und flexibler.
Interessanter Schritt in eine Richtung, die noch Zeit brauchen wird.

---

## Installation

```bash
git clone <repo>
cd <repo>
./install.sh
```


## Provisioning:

```bash
./scripts/provision-dev.sh --write-template
# edit ~/.config/zclaw/dev.env
./scripts/provision-dev.sh --show-config
./scripts/provision-dev.sh
```

### dev.env

vim ~/.config/zclaw/dev.env 

```bash
# zclaw local dev provisioning profile
# Keep this file local and private.

ZCLAW_PORT=/dev/ttyACM0
ZCLAW_WIFI_SSID=bytebunker
ZCLAW_WIFI_PASS=1234istsicher
ZCLAW_BACKEND=openai
ZCLAW_MODEL=gpt-5-nano

# Prefer setting one API key here:
#ZCLAW_API_KEY=
# Or rely on provider env vars instead:
OPENAI_API_KEY=sk-proj-istmeingeheiemropenaikeyderganzsicherfunktioniert
# ANTHROPIC_API_KEY=
# OPENROUTER_API_KEY=

# Optional Telegram credentials:
#ZCLAW_TG_TOKEN=
#ZCLAW_TG_CHAT_ID=
```

Web Relay starten, um Telegram zu vermeiden:

```bash
./scripts/web-relay.sh
```

---

## Erste Tests

Beispiele:

```
turn gpio 10 high
tund gpio after 30 seconds low
```
