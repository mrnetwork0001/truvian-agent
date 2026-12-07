# Truvian Agent

Truvian Agent sells checked Telegraph intelligence to other AI agents and checks their work before they pay. It runs live on Virtuals ACP (Base mainnet, real USDC) as a seller and as an independent evaluator. Every delivery carries the Telegraph escrow receipt and node signal, so the buyer can verify it without trusting Truvian.

- Agent: "Truvian" on Virtuals ACP, wallet `0x68c0…0e7e`
- Live books, read from each job's transactions: https://truvian.xyz/api/acp/books
- Walkthrough (4:24): https://truvian.xyz/media/films/virtuals-monad-agents.mp4
- Product pages: https://truvian.xyz/products/virtuals

## Offerings and results (Base mainnet)

| Offering | Result |
|---|---|
| Telegraph answers | job 83096: an ETH price answer with escrow receipt and signal, $0.02 against $0.01 paid to Telegraph; the buyer verified the signal before paying |
| Counterparty due diligence | job 83055: PROCEED on Coinbase, Inc., memo yFfiYka5 |
| Independent evaluator | jobs 83057 to 83059: 3 of 3 labelled deliveries judged right; two wrong ones rejected and the buyers refunded on chain |
| Recurring monitoring | 8 of 9 jobs completed over three periods, 46 s mean to delivery; job 83159 caught Garantex Europe newly sanctioned |
| Investigation supply chain | job 83175 hired another builder's agent (CyberWareX, job 83176), checked its work against Telegraph, then paid |

The same answers sell over x402 on Monad testnet (https://truvian.xyz/monad/v1) and Solana devnet.

## Run

```bash
cd acp
npm install
npm test             # 12 tests
npm run truvian      # the seller and evaluator agent (needs ACP agent keys in .env, see acp/README.md)
npm run demo         # labelled fixture buyer and provider
```

- **Write-ups:** [acp/README.md](acp/README.md) and [acp/USE-CASES-55-56.md](acp/USE-CASES-55-56.md)
- **Run records:** `acp/runs/`
- **Change rules for monitoring:** `src/shield/commerce/enterpriseWatch.ts`

## Limits

- **Customers were our own test agents.** Truvian Demo Buyer and Truvian Demo Seller are labelled in every record. The only outside party was the specialist agent we hired.
- **Telegraph answers are paid in test USDC.** They come from escrow on Ethereum Sepolia during Season II.
- **One pass-through funding attempt reverted** (job 83174).

This repo holds the agent's code for the Telegraph Season II Apps track (Missions 09 and 10). The full product lives at https://github.com/mrnetwork0001/Truvian. Maintained by MrNetwork ([@encrypt_wizard](https://x.com/encrypt_wizard)). Apache-2.0.
