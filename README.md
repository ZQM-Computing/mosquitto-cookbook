# Mosquitto Cookbook — configure MQTT listeners and message flows

<!-- ZQM-START -->
<!-- markdownlint-disable MD033 -->
<p align="center">
  <strong>ZQM Computing — Geospatial Engineering & Scientific Computing</strong><br>
  <a href="https://github.com/ZQM-Computing">ZQM Computing</a>
</p>
<!-- markdownlint-enable MD033 -->
<!-- ZQM-END -->

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

## Purpose and scope

A **Mosquitto cookbook** for MQTT broker setup, listeners, and pub/sub patterns. Patterns are drawn from the ZQM fleet's Mosquitto 2.1.2 installs (as of Oct 2026; verify against the current fleet). Honest caveat: broker authentication is an open fleet decision — Node-1 runs allow-anonymous on port 18883 (1883 sits in an excluded range) while Node-3 is localhost-only. This cookbook does not present allow-anonymous as settled policy; the auth pass lands when the decision does. It is intended for Engineers who move sensor and service messages over MQTT. Validate each pattern against your own data, software versions, and operating environment before adopting it.

## Status

**Status:** Active, public — four written design-stage patterns; runtime validation remains pending. This repository has no GitHub Actions workflow; its local layout test checks documented paths and repository files only, not Mosquitto broker behavior.

**What this repository is:** Mosquitto patterns — see the table below.

**What it contributes:** Part of the ZQM Computing geospatial portfolio. The umbrella index for the series is [geospatial-cookbooks](https://github.com/ZQM-Computing/geospatial-cookbooks).

**Standing:** This repository is maintained independently. Automated checks cover only the paths and environments configured in its workflows; they do not establish production readiness or operational certification.

## Who this is for

Engineers who move sensor and service messages over MQTT.

## Installation

See [docs/installation.md](docs/installation.md) for software setup, platform prerequisites, and verification boundaries.

## Prerequisites

- Mosquitto 2.1.2
- An MQTT client for the pub/sub passes
- Bash or PowerShell

## Quickstart

<badge color="warning">No runtime-validated quickstart</badge>

All four patterns are written but remain runtime-unvalidated. Pattern 01 describes a localhost-only broker and a three-message synthetic publish/subscribe round trip, but the Mosquitto 2.1.2 `mosquitto_sub -C 3` behavior and cleanup have not been confirmed on the target runtime. Review [pattern 01](examples/01-pub-sub/README.md) before a controlled local trial. Its `allow_anonymous true` setting is TEST-ONLY and must not be treated as fleet policy; the fleet authentication decision remains open. No CI workflow or passing runtime test is configured.

## Examples / Patterns

| # | Example | Status | What it demonstrates |
|---|---------|--------|----------------------|
| 01 | [01-pub-sub](examples/01-pub-sub/README.md) | Written | Publishing and subscribing across topics |
| 02 | [02-listener-ports](examples/02-listener-ports/README.md) | Written | Listener configuration, including excluded-port workarounds |
| 03 | [03-auth-note](examples/03-auth-note/README.md) | Written | Authentication options and the open fleet decision |
| 04 | [04-nodered-pairing](examples/04-nodered-pairing/README.md) | Written | Pairing with Node-RED flows (see nodered-cookbook) |

## Repository layout

```text
mosquitto-cookbook/
├── examples/01-pub-sub/
├── examples/02-listener-ports/
├── examples/03-auth-note/
├── examples/04-nodered-pairing/
├── README.md
└── LICENSE
```

## Validation

The repository has no GitHub Actions workflow. Its local layout test checks repository paths/files only; it does not start Mosquitto, validate listener binding, publish/receive MQTT messages, verify QoS behavior, test password-file cleanup, or exercise Node-RED integration. The expected three-message round trip remains design-only until tested against Mosquitto 2.1.2 on an isolated host. Historical fleet port observations do not validate these examples.

## Coordinate reference systems and spatial semantics

The pub/sub pattern uses three synthetic sensor-reading payloads and does not establish a spatial data model. It explicitly contains no real sensor locations or real-place data. Future location-bearing MQTT messages must define coordinate source, CRS, axis order, units, timestamp/timezone, and location precision; do not infer spatial semantics from topic names.

## Roadmap

- Run the pub/sub and listener examples against an isolated local broker, confirming listener binding and port assumptions.
- Validate authentication behavior with disposable credentials and confirm password-file cleanup before promoting the auth pattern beyond design-stage.
- Test the Node-RED pairing against a disposable flow endpoint; do not infer fleet readiness from static documentation.

## Data provenance and licensing

Pattern 01 uses synthetic station readings only. It does not contact real devices or publish actual location telemetry. Future integrations should document device/source identity, collection time, consent/access basis, schema version, and retention. Repository code and fixtures are MIT-licensed; Mosquitto, MQTT clients, contributed integrations, and external datasets retain their own terms.

## Performance and operational limits

No broker throughput, message latency, retained-message behavior, QoS delivery guarantees under failure, queue persistence, or concurrent-client capacity has been benchmarked. The three-message round-trip design is a teaching fixture, not a load test. Validate broker persistence, retry/reconnect behavior, message expiry, and resource limits with representative event rates before deployment.

## Security

The existing README's distinction is mandatory: `allow_anonymous true` is TEST-ONLY, not fleet policy. The fleet authentication decision remains open; Node-1's allow-anonymous listener and Node-3's localhost-only configuration are observations, not an endorsed common policy. Do not expose anonymous listeners beyond an isolated test environment. For deployment, use authenticated clients, least-privilege topic ACLs, TLS where appropriate, restricted listener interfaces, and managed credentials. Protect password files and review location-bearing payloads for sensitive data.

## Relationships

- **Flow integration:** [Node-RED cookbook](https://github.com/ZQM-Computing/nodered-cookbook) documents offline flow-structure validation; live MQTT pairing remains unvalidated.
- **Monitoring:** [Prometheus cookbook](https://github.com/ZQM-Computing/prometheus-cookbook) and [Grafana cookbook](https://github.com/ZQM-Computing/grafana-cookbook) cover separate metrics/dashboard layers.
- **Documentation relationship:** [geospatial-cookbooks](https://github.com/ZQM-Computing/geospatial-cookbooks) indexes the series.

### More from this series

- [nodered-cookbook](https://github.com/ZQM-Computing/nodered-cookbook) — Flow-based automation for geospatial and IoT triggers
- [grafana-cookbook](https://github.com/ZQM-Computing/grafana-cookbook) — Dashboards, datasources, and alerts for geospatial stacks
- [prometheus-cookbook](https://github.com/ZQM-Computing/prometheus-cookbook) — Metrics, scrape jobs, PromQL, and alert rules

## Maintenance

Maintained independently by ZQM Computing. The documented fleet version is Mosquitto 2.1.2; Node-1/Node-3 listener behavior and port choices are historical snapshots and should be rechecked. There is no Actions workflow. Keep authentication policy explicitly unresolved until an owner decision is recorded and tested.

## Contributing

A contributing guide lands with the first pattern pass. Report security issues to <zqmcomputing@gmail.com> — please do not open a public issue for those.

## License

MIT — see [LICENSE](LICENSE). Mosquitto, MQTT clients, integrations, and datasets retain their own terms.
