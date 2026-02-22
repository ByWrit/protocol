# ByWrit Protocol Specification

**Visibility**: Public (`bywrit/protocol`)
**License**: CC-BY-4.0

The open protocol specification for ByWrit's OIDC extensions, including agent identity claims aligned with the [OIDC-A 1.0 proposal](https://arxiv.org/abs/2509.25974).

## Contents

```
protocol/
├── spec/
│   ├── 01-overview.md              # Protocol overview and goals
│   ├── 02-agent-claims.md          # Agent identity claims (agent_type, agent_model, etc.)
│   ├── 03-discovery-extensions.md  # OIDC discovery document extensions
│   ├── 04-delegation-chains.md     # Phase 2: delegation chains with scope attenuation
│   ├── 05-ciba-extensions.md       # Phase 2: CIBA for sensitive operations
│   └── 06-rar-extensions.md        # Phase 2: Rich Authorization Requests
├── rfcs/                           # Proposed changes
├── examples/
│   ├── discovery-document.json     # Example /.well-known/openid-configuration
│   ├── id-token-human.json         # Example ID token (human flow)
│   ├── id-token-agent.json         # Example ID token (agent flow)
│   └── delegation-chain.json       # Example delegation chain (Phase 2)
└── LICENSE                         # CC-BY-4.0
```

## Phase 1 Claims

Standard OIDC claims plus optional agent identity claims:

```json
{
  "sub": "dev_01HXYZ...",
  "email": "dev@example.com",
  "email_verified": true,
  "kyc_verified": true,
  "verified_at": "2026-01-15T10:30:00Z",
  "agent_type": "coding",
  "agent_model": "claude-opus-4-6",
  "agent_provider": "anthropic",
  "agent_instance_id": "cli_session_abc123"
}
```

Agent claims are **optional and additive** — standard OIDC consumers that don't understand them simply ignore them.

## Standards Alignment

| Standard | Relevance |
|----------|-----------|
| OIDC-A 1.0 | Agent identity claims, discovery extensions |
| CIBA | Async human approval for sensitive operations (Phase 2) |
| RAR (RFC 9396) | Structured authorization details (Phase 2) |
| Token Exchange (RFC 8693) | Delegation chains (Phase 2) |
