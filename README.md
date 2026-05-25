# NFT Marketplace

An Anchor program for buying, selling, and offering on mpl-core NFTs with either SOL or any SPL token. The marketplace collects a configurable basis-point fee on every sale and mints a loyalty reward token to the buyer.

## How it works

A maker lists an asset under a named marketplace. The asset is escrowed by transferring ownership to a per-asset `Listing` PDA. A taker can either buy outright at the listed price (`buy_with_sol` / `buy_with_token`) or place an `Offer` PDA that locks funds until the maker accepts or the buyer cancels.

On every fulfilled sale:
- the maker receives `price - fee`,
- the marketplace `treasury` collects `fee` (in SOL or the payment mint),
- the buyer is minted reward tokens equal to the raw price paid (in base units of the rewards mint).

The admin can sweep treasury balances at any time via `claim_sol_fee` / `claim_token_fee`.

```mermaid
sequenceDiagram
    actor Maker
    actor Taker
    actor Buyer
    participant Program
    participant MplCore as mpl-core
    participant Treasury
    participant Rewards as Rewards Mint

    Maker->>Program: list(asset, price, [payment_mint])
    Program->>MplCore: transfer asset → Listing PDA
    Note over MplCore: asset escrowed

    Taker->>Program: buy_with_sol / buy_with_token
    Program->>Maker: price - fee
    Program->>Treasury: fee
    Program->>MplCore: transfer asset → Taker
    Program->>Rewards: mint(price) → Taker

    Buyer->>Program: make_*_offer(amount)
    Note over Program: amount escrowed in Offer PDA
    Maker->>Program: accept_*_offer
    Program->>Maker: amount - fee
    Program->>Treasury: fee
    Program->>MplCore: transfer asset → Buyer
    Buyer-->>Program: cancel_*_offer (alt)
    Note over Program: refund Buyer, close Offer
```

## Accounts

```mermaid
graph LR
    Admin -->|signs init| Marketplace
    Marketplace[Marketplace PDA<br/>seeds: marketplace + name<br/>admin, fee bps, name]
    Marketplace -->|seeds: treasury + marketplace| Treasury[Treasury PDA<br/>holds SOL + token ATAs]
    Marketplace -->|seeds: rewards + marketplace| RewardsMint[Rewards Mint PDA]
    Asset[mpl-core Asset] -->|seeds: listing + asset| Listing[Listing PDA<br/>maker, price, payment_mint?]
    Asset -->|seeds: offer + asset + buyer| Offer[Offer PDA<br/>buyer, amount, payment_mint?]
    Listing -.|escrows asset|.- Asset
    Offer -.|escrows SOL or token vault|.- Buyer
```

## Run

```bash
anchor build
anchor run testsvm
```

What that does:

1. `scripts/setup.sh` — `solana program dump`s `mpl-core` into `target/deploy/` (idempotent; cached after first run).
2. `cargo test` — runs the LiteSVM suite in-process against the freshly built `nft_marketplace.so`.
