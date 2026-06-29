# ccn-compliance

The **CCN compliance service** — a network-level service that checks and enforces
that nodes and messages conform to network rules, and keeps the audit trail.

## Role on the network

A core network/platform service. Likely responsibilities (scope to be confirmed):

- **Conformance** — validate node behaviour / messages against `ccn-fabric-schemas`.
- **Policy** — enforce network participation rules (and gate registry where relevant).
- **Audit** — durable, queryable record of network activity for accountability.

> Scope needs an explicit decision: protocol/schema conformance vs. regulatory and
> data-protection compliance vs. consent enforcement. Record it as an ADR in `ccn`.

## Depends on

- `ccn-fabric-schemas` (pinned release) for the rules it enforces.
- The fabric registry (for node policy/gating).

## TODO

- [ ] Define compliance scope (ADR).
- [ ] Define enforcement points (pre-registration, per-message, periodic).
- [ ] Pick the stack and audit store.

## License

TODO.
