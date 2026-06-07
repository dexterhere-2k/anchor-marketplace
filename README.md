# anchor-marketplace-core

An on-chain NFT marketplace on Solana built with Anchor and Metaplex Core. Sellers list MPL Core assets at a fixed SOL price, buyers purchase them and earn SPL reward tokens, and the marketplace admin collects a configurable protocol fee from each sale.

---

## What it does

The program handles the full lifecycle of a peer-to-peer NFT sale:

1. An **admin** initializes the marketplace with a name and a fee (in basis points). This creates the marketplace config account, a SOL treasury, and a rewards token mint.
2. A **seller** lists an MPL Core asset by transferring it into a listing PDA and setting a price in lamports.
3. A **buyer** purchases the listing — SOL flows to the seller (minus the fee), the NFT transfers to the buyer, and the buyer receives one reward token.
4. A **seller** can cancel their listing at any time and get the NFT back.
5. The **admin** can withdraw accumulated protocol fees from the treasury whenever they want.

---

## Program ID

`HHBCZzMZN2eNtQCKNexgkksuWMZwn8A5afBMTvUaKzEz`

---

## On-chain state

**Marketplace** — one per deployment, seeded by `["marketplace", name]`

Stores the admin key, the fee rate, PDA bumps, and the marketplace name.

**Listing** — one per listed asset, seeded by `["listing", asset_pubkey]`

Stores the seller, the asset address, the asking price, and the PDA bump. Closed automatically when bought or delisted.

---

## Reward tokens

Every buyer gets 1 reward token minted to them on purchase. The mint is owned by the marketplace PDA and has 6 decimals. The admin has no special control over the mint — only the program can mint.

---

## Getting started

You'll need Rust, Solana CLI, Anchor `0.31.1`, and Yarn.

```bash
# Build the program
anchor build

# Run the full test suite against a local validator
anchor test
```

---

## Source layout

```
programs/anchor-marketplace-core/src/
├── lib.rs                    # Entry point, instruction dispatch
├── state.rs                  # Marketplace and Listing account definitions
├── errors.rs                 # Custom program errors
└── instructions/
    ├── initialize.rs         # Set up marketplace, treasury, rewards mint
    ├── list.rs               # Transfer asset into listing PDA
    ├── buy.rs                # Execute purchase, distribute SOL, mint reward
    ├── delist.rs             # Return asset to seller, close listing
    └── withdraw_fees.rs      # Admin pulls SOL from treasury
tests/
└── anchor-marketplace-core.ts
```

---

## Stack

- `anchor-lang` `0.31.1`
- `anchor-spl` `0.31.1`
- `mpl-core` `0.11.1`
