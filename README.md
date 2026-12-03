# Liquidity Migration Hunter

**Solana liquidity and MEV-related market-activity monitoring — read-only**

Liquidity Migration Hunter is a read-only Solana monitoring application designed to observe activity associated with selected decentralized-exchange programs, retain discovered account and event records, and present monitoring information through a local dashboard.

It is a monitoring and research foundation. It is **not an MEV execution bot** and does not submit transactions. It does not guarantee MEV detection, profitable signals, or complete protocol decoding.

## Protocol coverage

- Raydium CPMM
- Raydium CLMM
- Raydium AMM v4
- Orca Whirlpools
- Meteora DLMM

Actual event visibility depends on configured program IDs, RPC provider capabilities, network conditions, and observed account activity.

## Main capabilities

- Solana RPC connectivity and WebSocket subscriptions where configured and supported.
- Monitoring of selected protocol programs and configured accounts.
- Account ownership and selected protocol-marker validation.
- Local SQLite persistence for account and event records.
- Dashboard visibility into connection state, protocol coverage, discovered accounts, event activity, slot information, and reconnect information.
- Reconnection with backoff after connection interruptions.
- Professional Edition: dashboard account filtering and CSV export of available account and event records.
- Agency / Commercial Edition: multi-instance launcher and per-instance configuration examples for ports, database paths, RPC endpoints, and watched accounts.

## Architecture

The application uses a modular TypeScript/Node.js structure.

| Area | Responsibility |
|---|---|
| Solana connectivity | RPC and WebSocket connection handling |
| Protocol monitoring | Program subscriptions and selected account checks |
| Monitoring engine | Receives and processes observed account activity |
| Persistence | Stores account and event records in SQLite |
| API and dashboard | Exposes monitoring state and dashboard information |
| Configuration | RPC endpoints, watched accounts, and runtime settings |

The Agency / Commercial multi-instance setup separates configured processes and database files. It is not a complete multi-tenant SaaS environment.

## Important technical limitations

Treat this project as a monitoring foundation, not a fully implemented MEV intelligence or trading system.

The current implementation does not establish complete, protocol-version-specific decoding for every supported pool layout. Do not assume it reliably extracts all pool mints, vault addresses, token decimals, reserves, verified liquidity values, CLMM tick arrays, or Meteora DLMM bin data.

It also does not guarantee definitive pool-creation classification, complete transaction or wallet attribution, complete historical backfill, or detection of every event.

Observed account activity is not proof of a new pool, liquidity migration, MEV opportunity, or profitable trade. Dashboard output is not a trading signal and must be independently verified.

## Read-only design

The application does not include wallet connection or custody, private-key storage or handling, transaction construction or signing, swap submission, or automated trading.

## Requirements

- Node.js 20 or later
- npm
- A Solana RPC endpoint
- A WebSocket-capable RPC endpoint for subscription functionality

Provider capabilities, rate limits, endpoint URLs, and credentials are controlled by the selected RPC provider.

## Installation

From the project directory:

```bash
npm install
cp .env.example .env
```

Configure the environment file and review the example watchlist and runtime configuration before starting the application. Never commit API keys, RPC credentials, private configuration, database files, or other secrets to a public repository.

Use the start and build commands listed in the `scripts` section of the `package.json` supplied with your edition.

## Configuration and operation

1. Configure the Solana RPC and, where available, WebSocket endpoint.
2. Review protocol program configuration and the account watchlist.
3. Choose a local database location with appropriate file permissions.
4. Start the application using the scripts supplied with your edition.
5. Open the dashboard using the host and port configured for that instance.
6. Monitor connection status and provider errors.
7. Independently verify account activity before drawing conclusions.

For Agency / Commercial deployments, review the included deployment guide and instance configuration examples. Secure each instance before exposing it to a network or allowing third-party access.

## Editions

| Edition | Listed price | Positioning |
|---|---:|---|
| Basic | USD $497 | Core read-only monitoring foundation |
| Professional | USD $997 | Adds dashboard filtering and CSV export |
| Agency / Commercial | USD $2,497 | Adds multi-instance launch configuration and deployment-oriented materials |

The purchased edition determines which files and features are supplied. Refer to the edition's accompanying terms and licence agreement.

## Security

- Keep RPC credentials and other secrets out of source control.
- Restrict dashboard/API access to trusted users and networks.
- Use secure infrastructure and appropriate access controls.
- Back up SQLite databases if records are important to your workflow.
- Review third-party RPC provider terms and rate limits.
- Do not expose an instance publicly without independently securing the host and application.

The Agency / Commercial multi-instance arrangement does not itself provide authentication, role-based access control, tenant isolation, TLS termination, a secrets vault, or cryptographic licence enforcement.

## Disclaimer

This software is supplied **AS IS** and **AS AVAILABLE**, subject to the applicable licence agreement and mandatory law. No updates, upgrades, maintenance, customization, or ongoing support are included or promised unless separately agreed in writing.

The software is provided for technical monitoring and informational purposes. It is not financial, investment, legal, tax, or trading advice. No guarantee is made regarding uninterrupted operation, compatibility with third-party services, completeness, accuracy, detection of every event, or any financial result.

Users are responsible for installation, configuration, deployment, security, compliance, verification of data, and decisions made using the software. Use the software at your own risk. Warranty exclusions, liability limitations, and refund terms are subject to applicable law and the accompanying licence agreement.

## Licence

Use of the software is governed by the Commercial Software Licence Agreement supplied with the purchased edition. No ownership is transferred by purchase. Redistribution, sublicensing, resale, or third-party hosting rights are not granted unless expressly authorized in writing.

---

**Project:** Liquidity Migration Hunter  
**Category:** Solana monitoring / MEV-related research tooling  
**Operating model:** Read-only
