<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/buynnex-corp/.github/main/profile/assets/byx-logo-dark.svg">
    <img src="https://raw.githubusercontent.com/buynnex-corp/.github/main/profile/assets/byx-logo-light.svg" alt="BYX" width="240">
  </picture>
</p>

<p align="center"><b>English</b> · <a href="https://github.com/buynnex-corp/.github/blob/main/profile/README.pt-BR.md">Português (Brasil)</a></p>

# Buynnex · BYX

Buynnex is developing BYX: its own blockchain and native coin for commerce, with tools to follow purchases and sales in physical, online, service and subscription businesses.

**Stage: pre-launch.** There is no public network and no coin available. No listing, date or price is confirmed.

[Website](https://buynnex.org/) · [Documentation](https://buynnex.org/docs/) · [Whitepaper](https://buynnex.org/whitepaper/) · [Project status](https://buynnex.org/docs/estado/)

## Objectives

- Launch the BYX coin and seek trading on exchanges, in parallel with building use cases. Each exchange makes its own independent decision.
- Develop open technology for all of commerce.
- Let buyers receive and consult receipts for free, also when they pay with Pix or a card. Using BYX is optional.
- Sustain the project with useful services at fair prices. Prices and fees are still under study.

## Products

| Product | Stage | Purpose |
| --- | --- | --- |
| BYX Proof | Under test | Organize receipts and show who declared or confirmed each event |
| BYX Passport | Planned | Optional record of inspections and repairs, without exposing the private receipt |
| BYX Connect | Planned | Integrate existing shop systems so a sale is not recorded twice |

## Architecture

Solid lines exist as code. Dashed lines are proposals or software outside the public repository.

```mermaid
flowchart LR
  apps["Shop and buyer applications"]:::outside -.-> node["byxd node<br/>Cosmos SDK modules"]
  node --- consensus["CometBFT consensus"]
  issuer["Receipt issuer and verifier"]:::outside -.-> node
  classDef outside stroke-dasharray: 5 5
```

## Repositories

- [**byx**](https://github.com/buynnex-corp/byx): the blockchain node `byxd` and its modules, under Apache-2.0. Start with its [README](https://github.com/buynnex-corp/byx#readme).

## Security

Do not report vulnerabilities in public issues. Use [private vulnerability reporting](https://github.com/buynnex-corp/byx/security/advisories/new).
