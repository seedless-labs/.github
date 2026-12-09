<p align="center">
  <img src="assets/banner-2026-10.png" alt="seedless labs" width="100%">
</p>

# seedless labs

**we build money tools on solana where the rules live onchain.** payouts in seconds, agents that spend under caps, markets priced by what really sells.

| | |
|---|---|
| **network** | solana mainnet and devnet |
| **company** | Seedless Labs, Inc. (delaware) · Seedless Labs Limited (nigeria) |
| **flagship** | [seedless](https://seedlesslabs.xyz), live since 24 september 2026 |

---

## what we build

### seedless, the money app
a money app for people who get paid in dollars. hold dollars and stocks, send money to anyone, and pay any nigerian bank account straight from the app, with no seed phrase and no SOL needed for fees. live on google play and the solana dApp store. the app and its backend are private. product: [seedlesslabs.xyz](https://seedlesslabs.xyz). the full app technical reference (architecture, fees, engineering notes, security) lives in the seedless repo at `docs/TECHNICAL_REFERENCE.md`, private, access on request.

### money that moves
| repository | what it is |
|---|---|
| [`strom`](https://github.com/seedless-labs/strom) | move usdc and sol from solana to near in one signature, no gas token needed |
| [`deadcheque`](https://github.com/seedless-labs/deadcheque) | post-dated cheques on solana: write it, print it, it pays itself on the date |

### agents under onchain rules
| repository | what it is |
|---|---|
| [`leash`](https://github.com/seedless-labs/leash) | your agent can be tricked. your money can't. |
| [`leash-pay`](https://github.com/seedless-labs/leash-pay) | an ai agent pays invoices through paypal behind a policy gate |
| [`agent-allowance`](https://github.com/seedless-labs/agent-allowance) | an ai agent pays from a capped usdc allowance, enforced onchain by a lazorkit session |
| [`hermes-money-rules`](https://github.com/seedless-labs/hermes-money-rules) | pay, split, sweep and alert on stablecoins from your own wallet, under a usdc cap you sign. gasless |
| [`mermail-settle-to-bank`](https://github.com/seedless-labs/mermail-settle-to-bank) | an email can trigger a payout to an approved bank beneficiary, never choose where it goes |
| [`perp-vault-guard`](https://github.com/seedless-labs/perp-vault-guard) | usdc vault whose manager trades perps via CPI, inside onchain limits |

### markets
| repository | what it is |
|---|---|
| [`bag-exit`](https://github.com/seedless-labs/bag-exit) | what your solana bags actually sell for, and a plan to sell without wrecking the price · [live](https://bag-exit.seedlesslabs.xyz) |
| [`exit-index`](https://github.com/seedless-labs/exit-index) | how much of each long-tail solana token is sellable within 5% price impact, published nightly · [live](https://exit-index.seedlesslabs.xyz) |
| [`rivals`](https://github.com/seedless-labs/rivals) | bet on your fpl mini-league, settled by rules nobody can bend |

### research and tools
| repository | what it is |
|---|---|
| [`passkey-dwallet-controller`](https://github.com/seedless-labs/passkey-dwallet-controller) | a pinocchio program that lets a WebAuthn passkey approve ika dwallet messages. devnet |
| [`loanshield`](https://github.com/seedless-labs/loanshield) | check what a loan really costs and fight back against loan app harassment |
| [`rejection-desk`](https://github.com/seedless-labs/rejection-desk) | rovo agent that turns app store rejections into jira work |
| [`seedless-labs-landing`](https://github.com/seedless-labs/seedless-labs-landing) | the website at seedlesslabs.xyz |

---

## hackathons

### won

| hackathon | result | prize | date |
|---|---|---|---|
| bags hackathon | winner (#5) | $26,000 | may 2026 |
| colosseum frontier: umbra side track | 2nd place | 3,000 USDC | may 2026 |
| colosseum frontier: encrypt / ika side track | award | 1,000 USDC | june 2026 |
| colosseum frontier: 100xdevs track | 2nd place | 2,000 USDG | july 2026 |

every prize was announced publicly by the sponsor and paid on-chain.

### entered

| hackathon | organiser | focus |
|---|---|---|
| stocklana | solana foundation | stocks held and sold straight to a bank |
| world's fair | colosseum | seedless |
| monad metropolis | monad | consumer products and payments |
| clock in | solana mobile | mobile |
| long tail | coingecko | bag-exit (trading) and exit-index (analytics) |
| prediction markets | solana | rivals |
| kiroween | kiro | deadcheque |
| codegeist | atlassian | rejection-desk |


---

<p>
  <img src="assets/logo.png" alt="seedless logo" width="40" align="left">
  <a href="https://seedlesslabs.xyz">seedlesslabs.xyz</a> · <a href="https://x.com/seedlesslabs">@seedlesslabs</a> · founder <a href="https://x.com/francis_codex">@francis_codex</a> · community <a href="https://t.me/seedless_users">t.me/seedless_users</a>
</p>
