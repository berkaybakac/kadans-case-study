# Architecture

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/architecture-dark.svg">
  <img alt="Architecture: ERP, headquarters panel, the Kadans server and branch Pi players inside the customer network; Tellal, the fleet hub and signed releases in the cloud" src="../assets/architecture-light.svg">
</picture>

## Components

| Component | Where it runs | Responsibility |
|---|---|---|
| **Kadans server** (Python, FastAPI) | The customer's Windows server, as one supervised Windows service | Owns schema, policy and credentials. Turns eligible ERP discounts into campaigns, sets each announcement's start window, and publishes one versioned plan per branch. |
| **ERP collector** (Go) | Same service | Reads the customer's SQL Server ERP read-only, per branch, on staggered, bounded schedules with parameterized queries. |
| **MQTT 5 broker** (Go, embedded) | Same service, behind Caddy over TLS WebSocket | Carries revision hints, device presence and live sound state, with per-device topic ACLs. It has no database access. |
| **Panel** (React, TypeScript) | The operator's browser | Branches filtered by region, music, opening hours, prayer silence, campaigns, users and audit history, in plain Turkish. |
| **Branch player** (Python) | A headless Raspberry Pi in the store | Caches the plan and its audio, decides locally what may play now, ducks the music, and reports what really happened. |
| **Tellal** | Cloud | The AI gateway: copy, speech, prepaid balances, the release catalog, the fleet view and sealed relays. See [Tellal](tellal.md). |
| **Fleet hub** (Go) | Cloud | Receives each customer server's fleet report and exposes Prometheus metrics for dashboards and Grafana alerting. |

## Two planes

- **Data plane: HTTPS, authoritative.** Players pull plans and audio, verify every file by its SHA-256 hash, and upload evidence of what they played. Retained uploads retry after an outage, and the server deduplicates them.
- **Control plane: MQTT 5, hints and state.** When a branch's plan changes, the broker publishes the new revision and the player fetches it over HTTPS at once. Players also poll every 20 seconds, so a missing broker only slows delivery. Acknowledgements and live state appear in the panel as status, never as proof of playback.

The server publishes desired state. A disconnected player follows its last verified plan until it receives a newer one.

## Integration with the customer's systems

- **ERP database.** The collector is the only process that opens a connection to the ERP. A connection change made in the panel waits as a candidate with its password sealed (AES-GCM) and replaces the working connection only after the collector's test passes. New warehouses become branches by themselves and stay passive before their first Pi connects.
- **Network and VPN.** Branches reach headquarters only over the customer's VPN. Players take their plans, audio, clock and updates from their own HQ server over verified TLS, so branch networks need no internet access for playback.
- **Windows server.** A Go supervisor runs the API, reverse proxy, broker and ERP workers as one Windows service beside native PostgreSQL bound to loopback, with checksum-pinned dependencies and its own virtual account.
- **Branch rollout.** Each night the server sends a sealed device bundle for branches still waiting for their Pi. Preparation checks plan access. Acceptance confirms connectivity, rejection stops preparation, and an unreachable server leaves a field check pending.

## Trust boundaries

- **Branch traffic stays on the customer's network and VPN.** The deployment keeps the branch endpoints on that private network.
- **Device identity comes only from the credential.** The server derives tenant, branch and device from it; request parameters never decide scope.
- **Cloud links are outbound.** The customer server publishes to the fleet hub and pulls signed releases from the catalog, so monitoring and updates need no inbound connection.
- **What leaves the customer's network**, all outbound:
  - verified facts and final speech text sent to Tellal;
  - branch and device names, health and optional phone numbers in the fleet report;
  - a support archive containing report fields and selected log files;
  - a nightly backup and new-branch device bundles, both sealed to a key that only the owner holds.

## Players in detail

- **One pure decision function**, `decide(plan, now, recent_history)`, chooses what may play. It does no I/O, so hours, prayer silence and clock trust are tested as a table of cases. A test keeps decision code free of I/O imports.
- **One sound policy, two copies.** Device and server hold byte-identical copies of the sound policy, enforced by a test, and both run one shared file of boundary cases.
- **Playback.** Separate mpv processes mix music and speech. Music ducks over 700 ms and returns over 1400 ms after speech exits.
- **Announcements never wait for music.** A plan activates once its announcements, prayer calendar and playlist verify by hash; tracks follow, and cleanup keeps storage bounded.

## From price to speaker

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/price-to-speaker-dark.svg">
  <img alt="ERP discount to store announcement, including music ducking" src="../assets/price-to-speaker-light.svg">
</picture>
