---
ticker: ADI
name: ADI
chain: ethereum
contract: "0x8b1484d57abbe239bb280661377363b03c89caea"
overall_score: 5.1
overall_verdict: FAIL
section_scores:
  revenue: 2
  foundation_team: 7
  insider_holdings: 4
  selling_behavior: 4
  tokenomics_supply: 4
  liquidity_market: 5
  product_development: 7
  adoption_customers: 6
  security_audits: 5
  regulatory: 7
  catalysts: 5
gates_failed: [revenue]
red_lines:
  hack_exploit: none found on the ADI token contract in this pass
  mint_path_live: "no owner() on the L1 ERC-20; totalSupply fixed at 999,999,999"
  team_wallet_to_exchange_during_pump: "ops Multisig routed to KuCoin and Crypto.com deposits; one Multisig send day in the MEXC window coincided with a +26% week (29 Jun 2026), but the day-count pump test is not significant"
  one_hop_sale_status: not_proven
  treasury_in_single_key_wallets: "no for tagged allocation Safes (8-of-10) and ops Multisig (2-of-3); some EOA hops between Multisig and CEX deposits are unlabeled"
  revenue_to_holders: "none automatic; gas fees are tiny and staking is described as a treasury-backed pool that avoids minting, not a fee share"
methodology_effective: 2026-11-16
revenue_reaches_holders: "no"
revenue_mechanism: "ADI is required gas on ADI Chain. DefiLlama shows ~$1.6k fees/revenue in 30 days. Docs describe staking into a treasury-backed pool that avoids minting. There is no burn, buyback, or fee share to holders."
pump_day_price_source: "MEXC ADI/USDT daily UTC closes"
pump_day_disclosure_quality: not_applicable
pump_day_undisclosed_penalty_applied: false
dual_review: not_run
attributions: []
price_usd: 6.96
price_source: "CoinGecko, 13 Dec 2026 ~6:40 AM MST"
last_updated: 2026-12-13
layout_version: 3
---

## 🧾 QUICK REVIEW CARD

### ADI · Overall grade **5.1 / 10 · ❌ FAIL**

**Summary:** ADI is the gas token of ADI Chain, a zkSync zkStack L2 with real institutional names behind it: Sirius International Holding (IHC) founded the ADI Foundation, and FIFA named ADI Predictstreet the official prediction-market partner for the World Cup 2026. The chain is live (Stage 0 on L2BEAT). The token is the weak spot. Circulating supply is about **0.87%** of a nearly 1B fixed supply, so the float is tiny against a ~$7B FDV. Chain fees are about **$1.6k in 30 days**. Nothing automatically routes that revenue to holders. An ops Multisig has been funding KuCoin and Crypto.com deposit addresses. The overall score fails the Revenue hard gate.

**🚨 Top warning:** almost all of the supply still sits in foundation allocation Safes, and the live chain is doing almost no fee volume. Partnership headlines are ahead of on-chain usage.

**Sections passed: 4 of 11**

| Section | Score | Result |
|---|:---:|:---:|
| 💰 Revenue | 2/10 | ❌ FAIL |
| 🏛️ Foundation & team | 7/10 | ✅ PASS |
| 🪙 Foundation / team holdings | 4/10 | ❌ FAIL |
| 📉 Selling behavior | 4/10 | ❌ FAIL |
| 📊 Tokenomics & supply | 4/10 | ❌ FAIL |
| 💧 Liquidity & market | 5/10 | ❌ FAIL |
| 🧑‍💻 Product & development | 7/10 | ✅ PASS |
| 🤝 Adoption & customers | 6/10 | ✅ PASS |
| 🛡️ Security & audits | 5/10 | ❌ FAIL |
| ⚖️ Regulatory | 7/10 | ✅ PASS |
| 📅 Catalysts & calendar | 5/10 | ❌ FAIL |

*Pass = 6 or more out of 10. Full details for every section follow below.*

---


# 🪪 ADI · ADI · 5.1 / 10 · ❌ FAIL

> **One line:** Real UAE-linked L2 and a FIFA partnership on paper; almost no fees, almost no float, and no path from chain revenue to the token.

| 📊 Market (CoinGecko, 13 Dec 2026 ~6:40 AM MST) | 🔗 On-chain (Ethereum, 13 Dec 2026) |
|---|---|
| **Price** $6.96 | **Token** [`0x8b14…caea`](https://etherscan.io/token/0x8b1484d57abbe239bb280661377363b03c89caea) `ADI` |
| **Market cap** ~$60.3M · **FDV** ~$7.0B | **`totalSupply()`** 999,999,999 · no `owner()` |
| **24h volume** ~$0.6–5.9M (varies by venue) | **Circulating (CoinGecko)** ~8.65M (**0.87%**) |
| **ATH** $8.89 (18 Sep 2026) | **ADI Chain** zkStack L2, chain ID 36900, gas = ADI |
| **Listings** KuCoin, Uniswap V3, LBank, MEXC, Kraken, Crypto.com | **Top allocation Safes** Community / Treasury / Private / Team / Partnerships (Etherscan-tagged) |

---

## 💰 Revenue — Does it make money? · 2/10 · ❌ FAIL

| Metric | Value | Source |
|---|---:|---|
| Chain fees, last 30 days | **~$1,624** | [Tier A] [DefiLlama ADI fees](https://defillama.com/chain/ADI), read 13 Dec 2026 |
| Revenue (DefiLlama `dailyRevenue`), last 30 days | **~$1,624** | [Tier A] DefiLlama (fees ≈ revenue series on this chain) |
| Where it goes | Gas paid in ADI on the L2; no published automatic burn or buyback | [Tier A] [ADI token utility docs](https://docs.adi.foundation/adi-token/adi-token-utility) |
| Holder accrual | **None automatic.** Staking is described as a treasury-backed pool that "avoids minting" | [Tier A] same docs |

**What it means:** The business on-chain is tiny. A few thousand dollars a month of fees against a ~$60M market cap and a ~$7B FDV is not a revenue story. **2**, so the Revenue hard gate fails.

- **Reaches holders (binary test, 16 Nov 2026 rules): No.** No burn, buyback, fee share, or fee-funded staking yield was found. Holders have no live claim on sequencer/gas revenue.

## 🏛️ Foundation & team — Who is in charge? · 7/10 · ✅ PASS

ADI Foundation was founded by **Sirius International Holding**, the technology arm of IHC. FIFA's own site names ADI Predictstreet as the official prediction-market partner for the World Cup 2026 ([inside.fifa.com](https://inside.fifa.com/tournament-organisation/commercial/news/adi-predictstreet-official-prediction-market-partner-fifa-world-cup-2026), 2 Apr 2026). Allocation wallets on Ethereum are Etherscan-tagged Safes with a shared 8-of-10 owner set. That is clearer than most new L2 launches. Full corporate filings beyond press and foundation docs were not re-audited line-by-line in this pass, so this stays a **7**, not a 9.

## 🪙 Foundation / team holdings — Who owns the supply? · 4/10 · ❌ FAIL

| Wallet (Etherscan tag) | Balance (ADI) | % of 999,999,999 |
|---|---:|---:|
| Community Fund `0x251593…` | 325,964,507 | 32.60% |
| Treasury Reserves `0x13d9b5…` | 228,703,703 | 22.87% |
| Private Investors `0x77e383…` | 120,000,000 | 12.00% |
| Team `0xe599f0…` | 100,000,000 | 10.00% |
| Partnerships `0xdcb9a6…` | 100,000,000 | 10.00% |
| Ops Multisig `0x5ebd96…` | ~10,497,716 | ~1.05% |

Top 10 holders hold about **98%** of supply. CoinGecko circulating is ~8.65M. That concentration, with Team/Private/Partnerships still sitting untouched in their Safes after the nominal 12-month cliff date, is a hard float problem. **4**.

## 📉 Selling behavior — Are they dumping? · 4/10 · ❌ FAIL

Ops Multisig [`0x5ebd96…`](https://etherscan.io/address/0x5ebd96d8a9c77c524f5bbd560ed5e0b538fc0679) (Nansen label "ADI Multisig" — lead only; activity verified on-chain) has sent ADI to:

- KuCoin deposit [`0x2ac6c1…`](https://etherscan.io/address/0x2ac6c14a34a2a79d1a97f61cbcb40e24e71c692b) — **581,310 ADI** (Nansen/Etherscan CEX)
- Uniswap V3 ADI-USDC 0.05% pool [`0x41a561…`](https://etherscan.io/address/0x41a561b972039a9ccb975a4c17b84c9f95099e15) — ~**1.70M ADI**
- EOAs that forwarded to Etherscan-tagged **Crypto.com Deposit** and **KuCoin Deposit** addresses (e.g. `0xd1a8…`, `0x92d7…`, `0xe24d…`, `0xf2fe…`)

**UTC pump-day test** (MEXC ADI/USDT daily closes; Multisig outs ≥50k ADI on days with a 5-day price history): base rates 9.5% / 2.0% / 0% at +10/20/30%. Hits 1 / 1 / 0 on 5 eligible days. One-sided binomial **p = 0.39 / 0.095 / 1.0** — **not significant**. Honesty note: with only **n = 5** eligible days this test has very low statistical power. "Not significant" here means *not proven*; it is **not** evidence of clean selling. The 29 Jun 2026 send (100k) landed on a +26.1% week; that single day does not meet the FAIL bar.

**Disclosure:** no project report ties these Multisig→CEX hops to market-making vs discretionary sale at trade level.

**Score: 4 (not proven).** Custody / OTC / market-maker routing is not ruled out. No silence penalty (no proven pump-day sale under the dual-label rule).

## 📊 Tokenomics & supply — How is it issued? · 4/10 · ❌ FAIL

Docs ([tokenomics overview](https://docs.adi.foundation/adi-token/adi-tokenomics-overview)): genesis **999,999,999**; Team 10%, Private 12%, Treasury 25%, Community 35%, Partnerships 10%, Liquidity 4%, Incentives 4%. Team/Private/Partnerships: 12-month cliff, 72-month vest. Monthly unlocks on the 9th. On-chain `totalSupply` matches. CoinGecko circulating (~8.65M) is far below the docs' TGE circulating table (~58.6M). The gap is a counting difference: the docs counted Liquidity/Incentives (and small Treasury/Community slices) as circulating on paper, but most of those tokens still sit in the tagged allocation Safes. It is **not** a hidden 50M dump (see addendum). FDV ~$7B on a sub-$2k monthly fee base is the main supply risk. **4**.

## 💧 Liquidity & market — Can you trade it? · 5/10 · ❌ FAIL

Listed on KuCoin, Uniswap V3 (Ethereum), LBank, MEXC, Kraken, Crypto.com. Nansen spot liquidity ~$1.6M; 24h volume swings from under $1M to several million. Tradeable, but thin versus FDV. **5**.

## 🧑‍💻 Product & development — Is it real software? · 7/10 · ✅ PASS

ADI Chain mainnet is live (docs, explorer, bridge). L2BEAT lists it as a **Stage 0** ZK rollup (gas token ADI, chain ID 36900, TVS ~$10.2M, UOPS ~0.14). GitHub org `ADI-Foundation-Labs`. Docs cover token utility, tokenomics, bridge, and stack. That is real product. Stage 0 means full training wheels. **7**.

## 🤝 Adoption & customers — Who uses it? · 6/10 · ✅ PASS

FIFA partnership is **Confirmed** on FIFA's site. DefiLlama shows PredictStreet TVL ~$640k on ADI and stablecoin balances on the chain (~$5.1M pegged USD + ~$11.4M pegged AED). DDSC / Palm USD claims exist in foundation/press material; the CBUAE-licence claim in our fact-check file remains blocked as press-only for scoring. Partnership quality is high; on-chain usage is still small. **6**.

## 🛡️ Security & audits — Has it been checked? · 5/10 · ❌ FAIL

Security model inherits zkSync / zkStack. L2BEAT Stage 0. The docs Audits page is live at [docs.adi.foundation/audits](https://docs.adi.foundation/audits) (our first pass hit a wrong URL and got a 404). It lists OpenZeppelin's [ADI Token Audit](https://www.openzeppelin.com/news/adi-token-audit) (published 9 Oct 2025; review window 16–23 May 2025; 5 issues, 0 critical/high/medium, all resolved) and a [Hacken ADI Chain page](https://hacken.io/audits/adi-chain/) ("3 audits"; individual report scopes were not checked line by line). The token is an upgradeable **UUPS proxy** whose upgrades are gated by `UPGRADER_ROLE`, with no timelock in the token code (see addendum). No ADI-token exploit found. Score unchanged at **5** pending Madman review.

## ⚖️ Regulatory — Any licences or cases? · 7/10 · ✅ PASS

Gibraltar prediction-market licence for ADI Predictstreet was previously **Confirmed**. FIFA's announcement references integrity monitoring for the World Cup product. UAE institutional sponsorship via Sirius/IHC is Confirmed in primary/foundation materials. No enforcement action against the token was found in this pass. **7**.

## 📅 Catalysts & calendar — What could move it? · 5/10 · ❌ FAIL

The FIFA World Cup 2026 **ended in July 2026**, so it is no longer a near-term catalyst. PredictStreet TVL is about **$640k** (DefiLlama, 13 Dec 2026). Remaining catalysts: BUIDL on ADI (announced Dec 2026, on-chain AUM Unverified), Anchorage adiUSD (targeted early 2027), any real DDSC / Palm USD settlement volume; possible vesting distributions after the Dec 2026 cliff. The same cliff and the tiny float cut both ways — unlock headlines can pressure price. No automatic buyback catalyst. **5**.

---

## 🔗 Evidence trail (selected)

| Item | Link |
|---|---|
| Token | https://etherscan.io/token/0x8b1484d57abbe239bb280661377363b03c89caea |
| Tokenomics docs | https://docs.adi.foundation/adi-token/adi-tokenomics-overview |
| Utility docs | https://docs.adi.foundation/adi-token/adi-token-utility |
| FIFA partnership | https://inside.fifa.com/tournament-organisation/commercial/news/adi-predictstreet-official-prediction-market-partner-fifa-world-cup-2026 |
| L2BEAT ADI | https://l2beat.com/scaling/projects/adi |
| DefiLlama ADI | https://defillama.com/chain/ADI |
| Ops Multisig | https://etherscan.io/address/0x5ebd96d8a9c77c524f5bbd560ed5e0b538fc0679 |
| Community Fund Safe | https://etherscan.io/address/0x251593a48cda579bc504030780a1d704ef2751b4 |
| Treasury Reserves Safe | https://etherscan.io/address/0x13d9b528d8dd6a77451e9e97c93838dac6bd5165 |

*Nansen labels are leads only. Every wallet and CEX hop cited above was checked on-chain and/or against Etherscan name tags.*

---


## Deeper Nansen & On-Chain Check, 13 Dec 2026 (MST) — advisory / factual addendum, unscored

A second pass after the first report mapped the unlabeled hops out of ops Multisig [`0x5ebd96…`](https://etherscan.io/address/0x5ebd96d8a9c77c524f5bbd560ed5e0b538fc0679) (Nansen "ADI Multisig" — lead only). **No scores changed.** Selling stays **4 (not proven)**. Nansen labels are leads; every wallet below was checked on-chain and/or against Etherscan name tags (P12).

### Ops Multisig → CEX relays

| Hop | What it does |
|---|---|
| [`0x7865417a…`](https://etherscan.io/address/0x7865417a4959627eb1f64c2e0cb60fa9bc244649) | Unlabeled EOA funded **only** by the Multisig. Forwards ADI to **Crypto.com Deposit** [`0xd1a8…`](https://etherscan.io/address/0xd1a8eb499abd9d953f3ae77ece4dd7b07bf3e083), **KuCoin Deposit** [`0x92d7…`](https://etherscan.io/address/0x92d705e8379d5782d6618eecb5644317e299f0f4), and **Kraken Deposit** [`0xda21…`](https://etherscan.io/address/0xda210e140405b9f94a5348167c803cda05f325d4) (~5.15M ADI total). |
| [`0xe8e55287…`](https://etherscan.io/address/0xe8e552871cdc9d7a6af10b809674489593ce85a8) | Same pattern (~1.50M ADI): Multisig → this EOA → Kraken / KuCoin / Crypto.com deposits. |
| [`0x1afc806d…`](https://etherscan.io/address/0x1afc806d8fda09ce9b9331ef9cc3c4239b9e8e55) → [`0x7947f77a…`](https://etherscan.io/address/0x7947f77a0f7d6ae0e2043491cd6e91b0d6afe9d8) | Multisig → unlabeled hop → Nansen "Trading Bot" lead → **Kraken** cluster. |

**Read:** these look like ops / market-maker **inventory relays**, not independent whales. Premium labels on the EOAs were empty — no named MM firm. Direct Multisig sends to KuCoin and Crypto.com (already in the main report) still stand; **Kraken** is the new third CEX. The UTC pump-day test is still not significant. Sale vs MM inventory is still **not proven** at trade level.

### Circulating supply gap (docs ~58.6M vs CoinGecko ~8.65M)

This is a **methodology difference**, not a missing 50M dump on the open market.

- CoinGecko circulating (~**8.65M**) lines up with the sum of **non-allocation** top holders (~**8.60M**): mostly CEX hot/deposit wallets, the Uni V3 pool, and a few smaller Safes/EOAs.
- The docs' TGE "circulating" table (~**58.6M**) counted Liquidity, Incentives, and small Treasury/Community bullets as circulating **on paper**. Most of those tokens still sit in the Etherscan-tagged **allocation Safes** (Community, Treasury, Team, Private, Partnerships), so exchanges correctly leave them out of float.

### Backers & partnerships (classification only)

| Bucket | What |
|---|---|
| **Confirmed live** | ADI Chain mainnet (L2BEAT Stage 0); ADI as gas; FIFA × ADI Predictstreet; DDSC on ADI (CBUAE-licensed; IHC-disclosed AED 110M / ~$30M transfer; ~$11M AED-peg supply on DefiLlama); Sirius founding of ADI Foundation; Gibraltar Predictstreet licence (prior Confirmed). |
| **Signed / early** | IHC + FAB + Sirius DDSC consortium (live but thin scale); $50M strategic raise (amount Confirmed in foundation release; **investor identity Unverified**); Chainlink reserve-feed work for DDSC (announced). |
| **Dec 2025 MoUs only** | BlackRock, Mastercard, Franklin Templeton — explore tokenization / payments / ADGM rails. **Not** live BlackRock/Mastercard/Franklin products on ADI. |
| **Unverified / weak** | Palm USD scale on ADI; "governments in 20+ countries"; M-Pesa (MoU only, not live production); fee revenue from DDSC/FIFA flowing to ADI holders (**none** automatic). |

**Bottom line unchanged:** the institutional names are real; on-chain fees are still tiny; holders still have **no** automatic claim on that revenue. Overall **5.1 · FAIL** (Revenue gate) stands.


## Verified Update, 13 Dec 2026 (MST) — advisory / factual addendum, unscored

**No scores, badges or rank changed.** Everything below was checked against on-chain state or primary sources on 13 Dec 2026 (MST).

### Token admin and upgrade risk (Ethereum RPC + verified source)

- ERC1967 implementation slot on [`0x8b1484…caea`](https://etherscan.io/token/0x8b1484d57abbe239bb280661377363b03c89caea) = [`0x9cb8142a…71C2`](https://etherscan.io/address/0x9cb8142aebbcdc60af7c97af897a67a8f3ca71c2) (verified source name `ADI`). The ERC1967 admin slot is empty, so this is a **UUPS** proxy: the upgrade check lives in the implementation.
- Verified source: `_authorizeUpgrade(...) onlyRole(UPGRADER_ROLE)`; `BURNER_ROLE` exists; there is no separate MINTER role. `DEFAULT_ADMIN_ROLE` controls the rescue functions and grants all roles. **There is no timelock in the token code.**
- `initialize()` granted `DEFAULT_ADMIN_ROLE` to the deployer EOA [`0x2e6BdB…cbD0`](https://etherscan.io/address/0x2e6bdb43d646524e81c3ce18ef600255a02ecbd0) (creation tx [`0x9b1255…c83f`](https://etherscan.io/tx/0x9b1255564f150a395152885467370c3bf205c78f232e45aae5ddebb8a244c83f), block 23,841,449).
- Today `hasRole` returns **false** for the deployer on DEFAULT_ADMIN, UPGRADER and BURNER. Admin was handed off. The ops Multisig `0x5ebd96…` also holds **none** of these roles.
- **Not independently verified:** the outside claim that a 2-of-3 Safe `0x21fC…1af6` now holds admin/upgrader. We did not complete the role-event scan or Safe owner/threshold read in this pass. Treat the current holder and threshold as **Unverified** until someone reads them on-chain.

### Audits

Docs Audits page is live and lists OpenZeppelin (token, 9 Oct 2025) and Hacken (chain). The OpenZeppelin scope was the `adi-token-smart-contract` repo at commit `520521db`. Whether that commit matches the deployed implementation was **not** byte-compared. We found no separately labelled "V2" audit.

### Kalshi

Kalshi denied the stronger readings of the World Cup deal. Its spokesperson told [Gambling Insider (7 Jul 2026)](https://www.gamblinginsider.com/news/170192/kalshi-and-adi-predictstreet-who-are-the-real-world-cup-winners): "Kalshi is not providing market-making services to ADI Predictstreet, nor is it investing in ADI Chain." Order-flow routing is only a possible **future** step. Treat any ADI material implying Kalshi liquidity or investment as **Contradicted** by Kalshi on the record. The co-branding / marketing partnership itself is Confirmed.

### New partnerships (classification)

| Item | Status | Source |
|---|---|---|
| BlackRock **BUIDL** launch on ADI via Securitize | **Announced** (10 Dec 2026). On-chain AUM on ADI: **Unverified**. DefiLlama's BUIDL page lists 8 chains, and ADI is not one of them. | ZAWYA, 10 Dec 2026 |
| Anchorage Digital **adiUSD** | **Signed / planned** for early 2027, not live | Anchorage press room, 9 Dec 2026 |
| KAIO institutional RWA | **Announced** | ZAWYA, 8 Dec 2026 |
| Fasset (UAE KYC / on-off ramp) | **Signed / early** | ZAWYA |
| H2O Hospitality (UAE travel / consumer payments) | **Signed / early** | PR Newswire |
| M-Pesa Africa | **MoU only**, not live production | Confirmed MoU |

**Bottom line unchanged:** headline names keep stacking up, but the one with real money attached (BUIDL) has no verifiable AUM on ADI yet. Fees are still tiny, and holders still have no automatic claim on revenue. Overall **5.1 · FAIL** stands.

---

**Research only. Not financial advice. Not a recommendation to buy or sell.**
