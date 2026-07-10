# Architecture — oldwest-github-actions

## Purpose

Reusable GitHub Actions for OldWest repositories

## System Context

```mermaid
graph TB
    subgraph OldWest Platform
        WEB[oldwest-web]
        API[oldwest-api]
        UI[oldwest-ui]
        SEARCH[oldwest-search]
        MEDIA[oldwest-media]
        AI[oldwest-ai]
    end

    subgraph Identity & Rewards
        OW[OldWest Accounts]
        EB[EtherBranch]
        ETH[Ethereum Network]
    end

    subgraph Infrastructure
        K8S[oldwest-kubernetes]
        TF[oldwest-terraform]
        DOCKER[oldwest-docker]
    end

    WEB --> API
    WEB --> UI
    API --> SEARCH
    API --> MEDIA
    API --> AI
    API --> OW
    API --> EB
    EB --> ETH
    API --> K8S
```

## Repository Role

| Attribute | Value |
|-----------|-------|
| Type | automation |
| Primary language | YAML |
| Upstream dependencies | See package manifest |
| Downstream consumers | OldWest platform services |

## Key Components

Document repository-specific components here as the project matures.

## Data Flow

1. Client requests enter through API gateway
2. Authentication via OldWest session + optional wallet verification (EtherBranch)
3. Business logic executes in service layer
4. Events published to analytics and audit pipelines
5. Rewards queued through EtherBranch payment engine

## Integration Points

| Service | Integration |
|---------|-------------|
| EtherBranch | Wallet linking, treasury, payouts |
| oldwest-openapi | API contract source of truth |
| oldwest-github-actions | Shared CI/CD workflows |
| oldwest-security | Vulnerability disclosure |

## Deployment

See [oldwest-kubernetes](https://github.com/oldwest/oldwest-kubernetes) and [oldwest-helm](https://github.com/oldwest/oldwest-helm) for production deployment.

## Further Reading

- [OldWest platform architecture](https://docs.oldwest.dev/architecture/platform)
- [RFC process](https://github.com/oldwest/oldwest-rfc)
- [Security threat model](https://github.com/oldwest/oldwest-security)
