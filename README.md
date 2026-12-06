# Casco Digital

Microsoft 365 and infrastructure engineer working in IT since 2012, based in Porto Alegre, Brazil. Casco Digital, founded in 2025, is my managed IT services company. This account holds the tools I built for that work: PowerShell for Microsoft 365 and Exchange Online, security reporting for small-business clients, and self-hosted automation.

[cascodigital.com.br](https://cascodigital.com.br)

[![Casco Digital Open Source Overview](overview.gif)](https://cascodigital.github.io/overview.html)

<sub>▶ <a href="https://cascodigital.github.io/overview.html"><strong>Watch the 20-second 1080p overview with sound</strong></a> &bull; Built using <a href="https://github.com/latent-spaces/brag">latent-spaces/brag</a>.</sub>

## Focus areas

- **Microsoft 365 and Exchange Online:** mail flow forensics, inbox rule auditing, archiving and MRM, shared mailbox administration
- **Identity and security:** Entra ID, MFA coverage, Secure Score, SPF/DMARC posture
- **Automation:** PowerShell 7, Microsoft Graph REST, Python, Bash, n8n
- **Self-hosted infrastructure:** Docker, Home Assistant, Linux servers, local LLM tooling

## Featured

**[skippy](https://github.com/cascodigital/skippy)**: architecture notes for the self-hosted home automation and AI operations platform that most of these repositories came from. Six layers from hardware to AI agents, how they depend on each other, and case studies of failures that were measured and fixed at the source.

**[m365-admin-toolkit](https://github.com/cascodigital/m365-admin-toolkit)**: PowerShell scripts for the gaps the admin portals leave open. It correlates trace and quarantine data by MessageId, finds inbox rules that never run, diagnoses mailboxes whose archive is not freeing space, and resets Teams or the new Outlook with a plan-then-apply step. Scripts that change state simulate first by default.

**[m365-report](https://github.com/cascodigital/m365-report)**: a monthly health and security report for each Microsoft 365 tenant, built on Graph REST with app-only authentication. It never shows a number it did not measure.

**[groupie](https://github.com/cascodigital/groupie)**: a Zune-inspired now playing screen for your TV. Your album covers drift as a mosaic and dive into the artist when a song starts, with big photos, a colour wash and one line of real trivia at a time, all from open data. One HTML page, [try it in the browser](https://cascodigital.github.io/groupie/).

**[BananaPhone](https://github.com/cascodigital/bananaphone)**: desktop dictation for IT support. It turns speech in Portuguese, Spanish or English into polished text and Jira notes, and coaches the language you are still learning. Runs on cloud models or fully offline with Ollama and Whisper.

## Repositories

### Microsoft 365 and MSP operations

| Repo | What it does |
|---|---|
| [m365-admin-toolkit](https://github.com/cascodigital/m365-admin-toolkit) | PowerShell toolkit for Microsoft 365, Exchange Online and Windows endpoint administration |
| [m365-report](https://github.com/cascodigital/m365-report) | Monthly Microsoft 365 health and security reports (HTML/PDF) via Graph REST |
| [the-guardian](https://github.com/cascodigital/the-guardian) | Email security audit that scores a domain's SPF, DMARC and MX posture ([live](https://cascodigital.com.br/diagnostico)) |
| [bananaphone](https://github.com/cascodigital/bananaphone) | Dictation to polished text and Jira notes, with a language coach |
| [popup-to-tab](https://github.com/cascodigital/popup-to-tab) | Edge extension that moves popup windows into tabs |

### AI and developer tooling

| Repo | What it does |
|---|---|
| [skippy](https://github.com/cascodigital/skippy) | Architecture notes and case studies for the self-hosted platform behind these repositories |
| [cockpit](https://github.com/cascodigital/cockpit) | Self-hosted search, daily LLM audit and memory injection for Claude Code, Codex and Gemini CLI sessions |
| [whatsapp-mcp-server](https://github.com/cascodigital/whatsapp-mcp-server) | Local WhatsApp message collector exposed to LLM clients as an MCP server |
| [rolo](https://github.com/cascodigital/rolo) | Taste profile from ListenBrainz history that an AI agent uses to build YouTube Music playlists |

### Self-hosted and home automation

| Repo | What it does |
|---|---|
| [kittlerverse](https://github.com/cascodigital/kittlerverse) | Docker hosts rendered as an interactive galaxy with live telemetry and controls |
| [subtitle-auto-translator](https://github.com/cascodigital/subtitle-auto-translator) | Batch subtitle translation for MKV libraries with Gemini and LibreTranslate |
| [skippy-tv](https://github.com/cascodigital/skippy-tv) | Android TV home screen with Plex and Home Assistant cards, live camera and house controls |
| [groupie](https://github.com/cascodigital/groupie) | Zune-inspired now playing screen for a TV, from ListenBrainz and open data |
| [kitchen-cast](https://github.com/cascodigital/kitchen-cast) | Home Assistant and Chromecast kitchen display |
| [b3-portfolio-dashboard](https://github.com/cascodigital/b3-portfolio-dashboard) | B3 stock portfolio dashboard for a TV kiosk |
| [hardmob-monitor](https://github.com/cascodigital/hardmob-monitor) | Token-protected RSS feed of new threads in a deals forum |

### Other

| Repo | What it does |
|---|---|
| [aurora-sweep-watchface](https://github.com/cascodigital/aurora-sweep-watchface) | Animated Wear OS watch face with a day/night cycle |

### Company

| Repo | What it does |
|---|---|
| [cascodigital-site-2026](https://github.com/cascodigital/cascodigital-site-2026) | Casco Digital website and remote support page on Cloudflare Pages |

All projects are MIT licensed unless noted.

If something here saved you time, you can [buy me a coffee](https://ko-fi.com/cascodigital). Entirely optional.

[![Ko-fi](https://img.shields.io/badge/Ko--fi-Buy%20me%20a%20coffee-FF5E5B?logo=ko-fi&logoColor=white)](https://ko-fi.com/cascodigital)
