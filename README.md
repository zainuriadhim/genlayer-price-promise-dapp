# Price Promise Arbiter — GenLayer dApp

**Live demo:** https://zainuriadhim.github.io/genlayer-price-promise-dapp/frontend/

Retailers advertise price-match promises, then make shoppers prove them through support tickets and screenshots. This dApp moves that arbitration on-chain: a shopper submits a merchant product URL and a competitor URL, and GenLayer validators independently fetch both live pages, check they really sell the same product/variant, extract current prices, and reach consensus on whether a refund is due.

## Why GenLayer

A normal smart contract cannot browse two product pages or judge whether they describe the same variant. A single off-chain reviewer can be biased or wrong. An Intelligent Contract with the Equivalence Principle gives a neutral, reproducible decision: consensus is on the verdict (exact) and the extracted prices (within 2%), while free-text reasons are stored for transparency but excluded from equivalence.

## Architecture

```text
frontend/index.html            single-file dApp (GenLayer JS SDK via CDN import map)
contracts/price_promise_arbiter.py   Intelligent Contract
package.json                   SDK dependency + local serve script
```

### Contract (`PricePromiseArbiter`)

| Method | Type | Description |
| --- | --- | --- |
| `submit_claim(product_name, merchant_url, competitor_url)` | write | Register a claim, returns its id |
| `resolve_claim(id)` | write | Validators fetch both pages and decide `price_match_due` / `no_match` / `inconclusive` |
| `get_claim(id)` | view | Full claim record as JSON |
| `list_claims()` | view | All claims summary as JSON |
| `get_stats()` | view | Totals by status |

Safeguards: page content is treated as untrusted data (prompt-injection guard), decisive verdicts require both prices, refund is computed deterministically from extracted prices, `inconclusive` claims can be re-resolved, resolved claims are final, and errors are prefixed (`[EXPECTED]` / `[EXTERNAL]` / `[TRANSIENT]` / `[LLM_ERROR]`) with validator agreement only on the same error class.

### Frontend

- Network selector: studionet, Bradbury testnet, Asimov testnet (`genlayer-js/chains`)
- Connect an injected wallet (EIP-1193) or use a generated, faucet-funded test account
- One-click deploy of the contract source from GitHub via `deployContract`, with explorer links
- Submit and resolve claims with full transaction lifecycle: fee estimation, `writeContract`, `waitForTransactionReceipt` (ACCEPTED), `waitForDecision`, `isSuccessful`
- Live claim list read from chain with `readContract`

## Run locally

```bash
npm install
npm run serve   # serves the repo at http://localhost:8000/frontend/
```

Or simply open the live demo above. To use it: pick studionet, click **Use generated test account**, click **Deploy contract**, then submit a claim with two real product URLs and resolve it.

## Limitations & roadmap

- Prices are extracted from rendered page text; heavily scripted shops may return `inconclusive`.
- The contract records the decision and refund amount; payout/escrow integration is the natural next layer.
- Merchant allow-lists and claim expiry windows would suit a production retailer integration.

Built for the GenLayer Builders program.
## Deployed contract (studionet)

- Contract: https://explorer-studio.genlayer.com/address/0x61Da8D125B8E40533B2D92b48f0C379CDdF44a29
- Verified end-to-end on 2026-12-15: claim 1 ("A Light in the Attic book", books.toscrape.com merchant vs competitor URL) resolved by validator consensus to `no_match` with both prices extracted as 51.77 GBP and refund 0.00.
- Paste the contract address into the live demo to inspect existing claims, or deploy your own instance from the demo.
