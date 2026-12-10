# Kadans

**I built Kadans to play music and spoken promotions for a grocery chain with 20+ registered branches. In the branch where it is active, the player has reported 500+ completed announcement plays ([field evidence](#field-evidence)).** Two rules shaped the system. Code supplies every price, and players keep their schedule when they lose contact with headquarters.

The server does not send play commands. It publishes a versioned plan for each branch: music, opening hours, prayer-time quiet periods and announcements. A player that missed a message is right again after its next fetch, an offline store keeps following its last plan, and proof of play arrives when it reconnects. Eligible discounts come from the chain's SQL Server ERP, the model writes only the words around placeholders, and code puts in every price.

I designed, built and run it as the sole engineer, from first commit to the customer's own server in under three months. A release passes a canary in our office before the customer's server installs it overnight by itself and reports back. Stores update in stages, and older players keep working because the server still serves their plan format.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/kadans-panel-flow-dark.gif">
  <img alt="Headquarters panel with a discount, announcement preview and music library" src="assets/kadans-panel-flow.gif">
</picture>

*The headquarters panel with test data. The source belongs to my employer.*

<sub>*Kadans* is Turkish for cadence; *Tellal* was the Ottoman town crier.</sub>

## At a glance

| | |
|---|---|
| **Role** | Sole software engineer: architecture, build, deployment into the customer's systems, releases and operations |
| **Runs on** | The customer's Windows server, Raspberry Pi players in the stores, and two cloud services I built: Tellal and a fleet hub |
| **Integrates with** | The customer's SQL Server ERP (read-only), branch network and VPN, and Windows server; Claude (Anthropic) and ElevenLabs through Tellal |
| **Delivery** | Under three months from first commit to first customer; two days later, after the office canary, its server [updated itself overnight to 1.2.1 and reported success](docs/milestones.md#L7) |
| **Stack** | Python, FastAPI, PostgreSQL, Go, MQTT 5, React, TypeScript, Raspberry Pi, Linux, PowerShell, GitHub Actions, Prometheus, Grafana |

**Audio sample** [MP3](assets/announcement-sample.mp3) · [video with the text](assets/announcement-sample.mp4). A sample in the production voice, generated from test data (8.9 s). *"Ayçiçek yağı 5 litre, 349 lira yerine 299 lira. Bu fırsat 20 Kasım tarihinde sizleri bekliyor."* (Sunflower oil, 5 litres: 299 lira instead of 349 lira. This offer awaits you on 20 November.)

## Field evidence

One of 23 registered branches was active. From 16 November to 04:30 on 26 November 2026 (local), its player reported 567 completed plays, including 233 on each of 24 and 25 November. The plan held 2,225 scheduled occurrences, repeats included, and the window opens a week before the first recorded play on 23 November, so the two numbers are not a completion rate. It reported 29.8 music hours and 14 prayer silences on 23 to 25 November.

## Architecture

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/architecture-dark.svg">
  <img alt="Architecture: ERP, headquarters panel, the Kadans server and branch Pi players inside the customer network; Tellal, the fleet hub and signed releases in the cloud" src="assets/architecture-light.svg">
</picture>

- **The server publishes state, never commands.** Each branch gets a versioned plan snapshot, and its player decides locally when an announcement may start, so music, hours and prayer silence carry on through network outages.
- **Two planes.** HTTPS is authoritative for plans, audio and proof of play. MQTT 5 carries revision hints, presence and live state; players also poll every 20 seconds, so a missing broker only slows delivery.
- **A store depends only on its own HQ server.** Speech generation, monitoring, support files, backups and updates reach the cloud through outbound connections from that server.

[Architecture](docs/architecture.md) · [From ERP price to speaker](docs/architecture.md#from-price-to-speaker)

## Key decisions

| Chosen | Why | Rejected |
|---|---|---|
| Declarative, versioned plan snapshots with SHA-256-addressed audio | Players fetch the current revision after a missed hint | Imperative play commands |
| Each occurrence is claimed on disk before ducking | A surviving unfinished claim is dropped after restart | At-least-once playback |
| The model writes words around placeholders; code inserts prices and dates | Keeps supplied prices and dates under code control | Checking numbers after generation |
| Version 1.4.0 budgets new speech against the next 24 hours of branch opening time | Speech spend follows the airtime stores can actually play | Voicing every discount on arrival |
| Opaque device credentials, stored only as digests and issued to a chosen branch | The server can revoke or rotate one device’s token | JWTs; pairing through an unauthenticated endpoint |
| Outbound-only fleet reporting over MQTT on port 443 | HQ initiates the monitoring connection | Inbound access or a remote VPN for operations |

Costs and rejected alternatives: [design decisions →](docs/decisions.md)

## Reliability: how it holds up

| When… | …the system |
|---|---|
| The network or the server is down | uses cached audio, opening hours, quiet intervals and unexpired start windows |
| The player restarts mid-announcement | drops the interrupted occurrence when its saved claim survives. A later occurrence can play |
| An announcement expires without proof of play | shows the player's reason in the panel, or flags the missing report |
| An ERP read fails | keeps offers without extending their start windows; only a successful read can withdraw them |
| One device credential repeatedly switches addresses | flags the possible duplicate in the panel and the fleet report |
| A release fails | the office canary gates automatic offers by default. During protected changeover, Setup attempts to restore the available prior release and any completed database backup, and attempts to report the outcome. The Pi updater attempts rollback if the restarted player fails its 90-second check |
| The model writes a number | rejects the template and allows up to two rewrites per admitted run. For rejected copy or an exhausted copy budget, Kadans can request speech for its standard sentence. New audio requires successful synthesis |
| HQ needs a replacement disk | a sealed off-site backup includes the server’s certificate authority so players can trust a restore at the same address |

[Engineering notes →](docs/engineering-notes.md)

## Built on Tellal

Kadans uses [Tellal](https://github.com/berkaybakac/tellal-case-study) for paid copy and speech. Claude drafts around placeholders, code inserts supplied prices and dates, and ElevenLabs renders the submitted text. Tellal checks scoped keys, prepaid credit and configured budgets. Copy and speech settle separately. Tellal also offers signed releases, relays sealed backups and displays fleet health.

## How I work

I document the trade-offs behind the architecture and releases. I removed the pre-play claim and hash checks individually and watched their tests fail. I use Claude Code and Codex daily as coding agents, within repository rules and tests I set, and I check every change and review finding against the code myself.

## Read more

- [Architecture](docs/architecture.md): components, the two planes, trust boundaries and integration with the customer's systems.
- [Design decisions](docs/decisions.md): what was chosen, why, what it costs, and what was rejected.
- [Engineering notes](docs/engineering-notes.md): how the system stays correct on store power, store networks and unattended servers.
- [Tellal case study](https://github.com/berkaybakac/tellal-case-study): the AI gateway.
- [Milestones](docs/milestones.md): how it reached its first customer.

I built the per-store predecessor to Kadans, with deployments documented at four locations. [AnnounceFlow case study](https://github.com/berkaybakac/announceflow-case-study) · [Source code](https://github.com/berkaybakac/announceflow). Kadans moves control to headquarters while each store still decides what to play.

Other production work: [Turnstile](https://github.com/berkaybakac/turnstile-case-study) · [Retail Price Checker](https://github.com/berkaybakac/retail-price-checker-case-study) · [Guardian Pickup](https://github.com/berkaybakac/guardian-pickup-case-study) · [all projects](https://github.com/berkaybakac)
