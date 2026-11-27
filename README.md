# TPMS Fleet

**Real-time tire pressure monitoring SaaS for commercial truck fleets.**

Low-cost Bluetooth tire sensors → an Android tablet acting as a gateway → a multi-tenant cloud API → a live dashboard and alerts for fleet managers.

> This is a showcase repository: architecture and engineering notes only. See [Why the source code isn't public](#why-the-source-code-isnt-public).

---

## The problem & value

- **Blowout prevention.** Under-inflated or overheating tires are a leading cause of roadside breakdowns and blowouts in heavy trucks. Catching a slow leak hours earlier turns an emergency into a scheduled stop.
- **Fuel economy and tire life.** Running tires below their target pressure increases rolling resistance and wears tires faster. Continuous monitoring keeps a whole fleet at spec.
- **Lower cost of entry.** TPMS from the large telematics platforms (e.g. Samsara, Motive) usually comes bundled with proprietary hardware and per-vehicle subscriptions. TPMS Fleet uses inexpensive off-the-shelf BLE sensors and an Android tablet, so small and mid-size fleets can afford it.

## Key features

- **Live fleet dashboard.** Every truck's tire status streams in real time over WebSockets (SignalR).
- **Interactive tire diagram.** A per-truck layout generated from configurable axle templates, with color-coded pressure, temperature and battery for each tire position.
- **Alert engine.** Low/high pressure, high temperature, low battery and sensor-offline alerts, each with Warning/Critical severity, de-duplication, escalation, auto-resolve and acknowledgement.
- **Configurable thresholds.** Threshold profiles resolve in this order: per-tire override → vehicle profile → org default → system default.
- **Android BLE gateway.** Passively scans, decodes and batches sensor readings, then uploads them to the API.
- **Sensor provisioning.** Newly seen sensors auto-register as *unassigned* and are bound to a tire position from the app.
- **Multi-tenant and secure.** Org-scoped data isolation, JWT access and refresh tokens, user management and an audit log.
- **Pressure history.** Trend charts and sparklines per tire, with automatic retention cleanup of old readings.

## Screenshots

<p align="center">
  <img src="docs/screenshots/dashboard.png" alt="Fleet dashboard, desktop web view" width="100%">
  <br><em>Fleet dashboard (React Native app in a desktop browser): fleet health at a glance, with per-truck severity and sensor coverage.</em>
</p>

<table>
  <tr>
    <td align="center" width="50%">
      <img src="docs/screenshots/dashboard-tablet.png" alt="Fleet dashboard on the Android tablet" width="90%">
      <br><em>The same dashboard on the Android tablet gateway.</em>
    </td>
    <td align="center" width="50%">
      <img src="docs/screenshots/tire-diagram.png" alt="Truck detail tire diagram" width="90%">
      <br><em>Truck detail: live pressure, temperature and battery for each tire position.</em>
    </td>
  </tr>
</table>

<sub>Screenshots use simulated demo data.</sub>

## Architecture

```mermaid
flowchart LR
    S["BLE TPMS sensors<br/>(on each tire)"] -- "BLE advertisements<br/>(passive)" --> G

    subgraph Tablet["Android tablet gateway (React Native)"]
        G["Scanner + decoder"] --> B["Batch buffer<br/>(periodic flush)"]
    end

    B -- "HTTPS + bearer token<br/>batched readings" --> API

    subgraph Cloud["Azure"]
        API[".NET 8 Web API"] --> AE["Alert engine<br/>+ threshold resolver"]
        API --> DB[("Azure SQL<br/>EF Core")]
        AE --> DB
        BG["Background jobs<br/>offline monitor · retention"] --> DB
        API -- "SignalR hub" --> RT(("Real-time<br/>events"))
    end

    RT --> M["React Native app<br/>fleet dashboard + alerts"]
```

**Data flow.**
1. A sensor broadcasts pressure, temperature and battery level.
2. The gateway filters advertisements by manufacturer ID, decodes them and buffers them.
3. The gateway flushes the buffer in batches to the API.
4. The API resolves sensor → tire position → truck, stores the reading, evaluates thresholds and raises or resolves alerts.
5. The API pushes the reading over SignalR to the React Native app, the product's single frontend for fleet managers and gateway operators.

## Tech stack

| Layer | Technology |
|---|---|
| Backend API | .NET 8, ASP.NET Core Web API, SignalR, hosted background services |
| Data | Azure SQL Database, Entity Framework Core (code-first migrations) |
| Auth | JWT bearer access tokens + refresh tokens, org-scoped global query filters |
| App & gateway (single frontend) | React Native (Expo), TypeScript, `react-native-ble-plx`, Expo Router |
| Testing & tooling | xUnit (backend), Jest (mobile), Python fleet simulator for load and demo data |
| Cloud | Microsoft Azure |

## Key engineering decisions

| Decision | Why |
|---|---|
| **Passive BLE scanning instead of GATT connections** | The sensors broadcast their data in advertisement packets, so the gateway never connects to them. One tablet can monitor every tire on a truck at once with no pairing, no connection limits and lower battery drain on both sides. |
| **Alert severity bucketing that separates real breaches from connectivity gaps** | A sensor that goes offline raises a Critical alert in the feed, but the status shown on a truck is computed separately. A real pressure or temperature breach always outranks an offline sensor, and "Offline" is its own bucket. Dispatchers can tell a flat tire from a dead signal at a glance. |
| **Scan state in a module-level store** | Scanning, the decoded-sensor list and the upload buffer live in a module-level store (subscribed to with `useSyncExternalStore`), not in screen state. Gateway collection keeps running when the user navigates to other screens. |
| **Self-healing sensor binding on ingest** | Every incoming reading also repairs its sensor's record. Unknown sensors are auto-registered as unassigned, offline sensors flip back to online, and stale bindings (for example after a vehicle is removed) are reset. Data inconsistencies fix themselves without manual clean-up. |
| **EF Core migrations applied automatically on deploy** | The API applies pending migrations at startup, so the schema always matches the deployed code and releases need no manual database step. |
| **Bearer-token device auth** | The gateway uploads readings with the signed-in user's JWT, the same as every other endpoint, replacing an earlier per-org shared API key. Readings are tied to an authenticated user and org, and there is no long-lived static secret on devices. |

## My role

**Co-founder & lead developer.** I designed and built the backend API, the Android BLE gateway and mobile app, and the data model. That covers the multi-tenant schema, the alert and threshold engine, the real-time pipeline and the cloud deployment.

## Why the source code isn't public

TPMS Fleet is a co-founded commercial product under active development, so the code is proprietary. I'm happy to do a live walkthrough of the codebase and architecture in an interview.

## Built with Claude Code

I used [Claude Code](https://claude.com/claude-code) (Anthropic's AI coding agent) as a pair programmer for scaffolding, debugging, refactoring and documentation. I owned the architecture and design decisions and reviewed all of the code.

## Status & roadmap

- [x] End-to-end pipeline: sensor → gateway → API → live dashboard and alerts
- [ ] Pilot preparation with an initial fleet
- [ ] Slow-leak prediction (ML on pressure trends)
- [ ] Role-based accounts (admin / fleet manager / driver)
- [ ] Google Play Store release

## Contact

- **GitHub:** [charaneesh21](https://github.com/charaneesh21)
- **LinkedIn:** [linkedin.com/in/charaneesh-gadikota-565085187](https://www.linkedin.com/in/charaneesh-gadikota-565085187)
