# Installation and runtime prerequisites

All four patterns are design-stage and runtime-unvalidated. The README describes Mosquitto 2.1.2. Pattern 01's `allow_anonymous true` is explicitly test-only, not fleet policy or a safe default.

Use the official [Eclipse Mosquitto installation documentation](https://mosquitto.org/download/) for the selected OS and exact release. Install the broker and matching client tools (`mosquitto_pub`, `mosquitto_sub`) from the same trusted source.

Verify:

```bash
mosquitto -h
mosquitto_pub -h
mosquitto_sub -h
```

Do not start a broker on a non-loopback interface without authentication, authorization, TLS, and firewall controls. For local tests, use an isolated disposable config and loopback listener only. Never copy the anonymous test setting into a shared environment.

Before promoting pattern 01, test synthetic publish/subscribe, QoS, listener binding, authentication, and cleanup on an isolated host with throwaway credentials.

**Status: vendor installation path documented; runtime broker behavior remains unverified.**
