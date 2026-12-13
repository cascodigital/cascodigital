# Casco Digital

Microsoft 365 and infrastructure engineer working in IT since 2012, based in Porto Alegre, Brazil. Casco Digital, founded in 2025, is my managed IT services company. This account holds the tools I built for that work: PowerShell for Microsoft 365 and Exchange Online, security reporting for small-business clients, and the self-hosted platform at home where most of the rest started.

[cascodigital.com.br](https://cascodigital.com.br)

[![groupie: the album mosaic dives into the artist when a song starts](media/groupie-dive.webp)](https://github.com/cascodigital/groupie)

<sub><b><a href="https://github.com/cascodigital/groupie">groupie</a></b>: a Zune-inspired now playing screen for the TV. When a song starts, the album mosaic dives into the artist, with a colour wash, the play count and real facts from open data. One HTML page, <a href="https://cascodigital.github.io/groupie/">try it in the browser</a>.</sub>

## What it looks like

Real screens from projects in daily use.

<table>
<tr>
<td colspan="2"><a href="https://github.com/cascodigital/skippy-tv"><img src="media/skippy-tv-central.jpg" alt="Skippy Central: Plex home with continue watching and YouTube Watch later"></a><br><sub><b><a href="https://github.com/cascodigital/skippy-tv">skippy-tv 2.0</a></b>: Skippy Central, a TV launcher that browses the Plex library and the YouTube account in one place (continue watching, next episodes, Watch later, search across both) and hands playback to the official app with one OK.</sub></td>
</tr>
<tr>
<td width="50%"><a href="https://github.com/cascodigital/skippy-tv"><img src="media/skippy-tv-house.jpg" alt="House screen with camera, live solar and grid power, lights, doors and per-device consumption"></a><br><sub><b>skippy-tv House screen.</b> Camera, live solar and grid power, lights, doors and who is using the electricity, from Home Assistant.</sub></td>
<td width="50%"><a href="https://github.com/cascodigital/skippy-tv"><img src="media/skippy-tv-movies.jpg" alt="All movies of the Plex library on one screen"></a><br><sub><b>skippy-tv movies.</b> The whole Plex movie library on one screen, with filters and the trailer playing behind the focused title.</sub></td>
</tr>
<tr>
<td width="50%"><a href="https://github.com/cascodigital/bananaphone"><img src="media/bananaphone.jpg" alt="BananaPhone dictating in English with the language coach"></a><br><sub><b><a href="https://github.com/cascodigital/bananaphone">BananaPhone 4</a></b>: speech in Portuguese, Spanish or English turned into polished text and Jira notes, with a language coach.</sub></td>
<td width="50%"><a href="https://github.com/cascodigital/kittlerverse"><img src="media/kittlerverse.jpg" alt="Docker hosts rendered as a galaxy with live container telemetry"></a><br><sub><b><a href="https://github.com/cascodigital/kittlerverse">kittlerverse</a></b>: two Docker hosts rendered as a galaxy, with live CPU, memory, restarts, alerts and controls.</sub></td>
</tr>
<tr>
<td width="50%"><a href="https://github.com/cascodigital/cockpit"><img src="media/cockpit.jpg" alt="Session archive with the daily audit dashboard"></a><br><sub><b><a href="https://github.com/cascodigital/cockpit">cockpit</a></b>: every Claude Code, Codex and Gemini CLI session from several machines, searchable, with a nightly audit and memory fed back into the next session.</sub></td>
<td width="50%" align="center"><a href="https://github.com/cascodigital/aurora-sweep-watchface"><img src="media/watch.jpg" alt="Wear OS watch face through the day: sunrise, noon, dusk and night"></a><br><sub><b><a href="https://github.com/cascodigital/aurora-sweep-watchface">aurora-sweep-watchface</a></b>: Wear OS face that follows the real sun, weather and season.</sub></td>
</tr>
<tr>
<td width="50%"><a href="https://cascodigital.com.br"><img src="media/casco-site.jpg" alt="Casco Digital website home page"></a><br><sub><b><a href="https://github.com/cascodigital/cascodigital-site">cascodigital-site</a></b>: the company site, static HTML/CSS/JS on Cloudflare Pages.</sub></td>
<td width="50%"><a href="https://cascodigital.com.br/diagnostico"><img src="media/casco-diagnostico.jpg" alt="Free email security check on the Casco Digital site"></a><br><sub><b><a href="https://github.com/cascodigital/the-guardian">the-guardian</a></b>: free SPF, DMARC and MX check for any domain, running <a href="https://cascodigital.com.br/diagnostico">live on the site</a>.</sub></td>
</tr>
<tr>
<td colspan="2"><a href="https://github.com/cascodigital/skippy#what-it-looks-like"><img src="media/travel-map.jpg" alt="Travel photo map: photo clusters over Europe and the same map zoomed into one city"></a><br><sub><b>Travel photo map</b> (part of <a href="https://github.com/cascodigital/skippy">skippy</a>): every photo from past trips on one map. Clicking a cluster flies into it and the labels step down from destination to city to street.</sub></td>
</tr>
</table>

## Featured

**[groupie](https://github.com/cascodigital/groupie)**: the now playing screen at the top. Album covers from ListenBrainz, artist photos and one line of real trivia at a time, all from free and open sources. No install: one HTML page, with an optional companion for instant detection and player controls.

**[skippy-tv](https://github.com/cascodigital/skippy-tv)**: the TV launcher above, the most starred repository here. Version 2.0 boots into Skippy Central (Plex and YouTube in one home, trailers behind the focused title, a House screen with live Home Assistant data and a screensaver). It also ships the classic starship-bridge home for Fire TV and Hisense VIDAA sets, and a camera player with about 1 s latency on weak boxes (hand-written MPEG-TS demuxer feeding hardware decode). Everything house-specific lives in one `house.json`.

**[m365-admin-toolkit](https://github.com/cascodigital/m365-admin-toolkit)**: PowerShell scripts for the gaps the admin portals leave open. It correlates trace and quarantine data by MessageId, finds inbox rules that never run, diagnoses mailboxes whose archive is not freeing space, and resets Teams or the new Outlook with a plan-then-apply step. Scripts that change state simulate first by default.

**[m365-report](https://github.com/cascodigital/m365-report)**: a monthly health and security report for each Microsoft 365 tenant, built on Graph REST with app-only authentication. It never shows a number it did not measure.

**[BananaPhone](https://github.com/cascodigital/bananaphone)**: desktop dictation for IT support. Speech in three languages becomes polished text and Jira notes, with a coach for the language you are still learning. Runs on cloud models or fully offline with Ollama and Whisper.

**[skippy](https://github.com/cascodigital/skippy)**: architecture notes for the self-hosted home automation and AI operations platform behind most of these repositories. Six layers from hardware to AI agents, and case studies of failures that were measured and fixed at the source.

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

### Screens, home automation and self-hosting

| Repo | What it does |
|---|---|
| [skippy-tv](https://github.com/cascodigital/skippy-tv) | TV launcher for Plex and YouTube with a House screen from Home Assistant (Android TV, Fire TV, Hisense VIDAA) |
| [groupie](https://github.com/cascodigital/groupie) | Zune-inspired now playing screen for a TV, from ListenBrainz and open data |
| [kittlerverse](https://github.com/cascodigital/kittlerverse) | Docker hosts rendered as an interactive galaxy with live telemetry and controls |
| [aurora-sweep-watchface](https://github.com/cascodigital/aurora-sweep-watchface) | Wear OS watch face that follows the real sun, weather and season |
| [subtitle-auto-translator](https://github.com/cascodigital/subtitle-auto-translator) | Batch subtitle translation for MKV libraries with Gemini and LibreTranslate |
| [kitchen-cast](https://github.com/cascodigital/kitchen-cast) | Home Assistant and Chromecast kitchen display |
| [b3-portfolio-dashboard](https://github.com/cascodigital/b3-portfolio-dashboard) | B3 stock portfolio dashboard for a TV kiosk |
| [hardmob-monitor](https://github.com/cascodigital/hardmob-monitor) | Token-protected RSS feed of new threads in a deals forum |

### Company

| Repo | What it does |
|---|---|
| [cascodigital-site](https://github.com/cascodigital/cascodigital-site) | Casco Digital website and remote support page on Cloudflare Pages |

All projects are MIT licensed unless noted.

If something here saved you time, you can [buy me a coffee](https://ko-fi.com/cascodigital). Entirely optional.

[![Ko-fi](https://img.shields.io/badge/Ko--fi-Buy%20me%20a%20coffee-FF5E5B?logo=ko-fi&logoColor=white)](https://ko-fi.com/cascodigital)
