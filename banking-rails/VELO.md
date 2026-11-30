---
ticker: VELO
name: Velo
chain: stellar
contract: "VELO-GDM4RQUQQUVSKQA7S6EM7XBZP3FCGH4Q7CL6TABQ7B2BEJ5ERARM2M5M (Stellar); BSC 0xf486ad071f3bee968384d2e39e2d8af0fcf6fd46"
overall_score: 3.6
overall_verdict: FAIL
section_scores:
  revenue: 1
  foundation_team: 5
  insider_holdings: 3
  selling_behavior: 4
  tokenomics_supply: 4
  liquidity_market: 4
  product_development: 5
  adoption_customers: 3
  security_audits: 6
  regulatory: 5
  catalysts: 4
gates_failed: [revenue]
red_lines:
  hack_exploit: "none found"
  mint_path_live: "no: Stellar issuer locked (master weight 0, thresholds 0), so no further issuance"
  team_wallet_to_exchange_during_pump: "not proven: no Stellar account is publicly attributed to Velo Labs (the labelled directory sits behind a payment wall)"
  one_hop_sale_status: none_found
  entity_concentration: "top 10 Stellar accounts hold 49.3%; ~6.4B (27%) not counted as circulating"
methodology_effective: 2026-11-16
revenue_reaches_holders: "no"
revenue_mechanism: "About $1.5k of fees in a year and no buyback, burn or fee share."
pump_day_price_source: "Gate VELO_USDT UTC daily closes, re-run 16 Nov 2026 with scripts/pump_day_test.py (50 of 360 days); the body's earlier count used no pump-day test in the body"
pump_day_disclosure_quality: not_applicable
pump_day_undisclosed_penalty_applied: false
dual_review: not_run
attributions: []
price_usd: 0.003042
price_source: "CoinGecko, 16 Nov 2026 ~8:40 AM MST"
last_updated: 2026-11-16
layout_version: 3
---

## 🧾 QUICK REVIEW CARD

### VELO · Overall grade **3.6 / 10 · ❌ FAIL**

**Summary:** VELO is the utility token of Velo Labs, a payments company in Thailand. It is issued on Stellar, with a bridged BSC copy. Issuance is permanently closed because the Stellar issuer account is locked, which is the token's one structural positive. The token earns essentially nothing: DefiLlama tracks **$1,468 of fees over the past year ($81 in the last 30 days)** for the Velo Finance protocol. Ownership is opaque: the top 10 accounts hold 49.3% of supply, and none of them carries a public label. The revenue gate fails.

**🚨 Top warning:** concentration with no attribution. Two multisig accounts (a 2-of-4 holding **2.49B, 10.4%**, and a 4-of-6 holding **1.57B, 6.6%**) (**Correction 30 Nov 2026 (MST):** neither is a true 2-of-4 or 4-of-6; see the signer-weight note in the 30 Nov update) plus eight single-key accounts hold **49.3% of all VELO**. CoinGecko counts about **6.4B VELO (27%) as not circulating**. Which of these belong to Velo Labs is not disclosed on-chain. Promised staking and "Treasury as a Service" are still undated, and the project's Q3 2026 white-label partner had not been announced by Q3's end. Every link is in the 🔗 Evidence trail below.

**Sections passed: 1 of 11**

| Section | Score | Result |
|---|:---:|:---:|
| 💰 Revenue | 1/10 | ❌ FAIL (hard gate) |
| 🏛️ Foundation & team | 5/10 | ❌ FAIL |
| 🪙 Foundation / team holdings | 3/10 | ❌ FAIL |
| 📉 Selling behavior | 4/10 | ❌ FAIL (not proven) |
| 📊 Tokenomics & supply | 4/10 | ❌ FAIL |
| 💧 Liquidity & market | 4/10 | ❌ FAIL |
| 🧑‍💻 Product & development | 5/10 | ❌ FAIL |
| 🤝 Adoption & customers | 3/10 | ❌ FAIL |
| 🛡️ Security & audits | 6/10 | ✅ PASS |
| ⚖️ Regulatory | 5/10 | ❌ FAIL |
| 📅 Catalysts & calendar | 4/10 | ❌ FAIL |

*Pass = 6 or more out of 10. Full details for every section follow below.*

---


# 🪪 VELO · Velo · 3.6 / 10 · ❌ FAIL

> **One line:** Supply is capped, but the token earns about $1.5k a year and half of it sits in unlabelled accounts.

| 📊 Market (CoinGecko, 16 Nov 2026 ~8:40 AM MST) | 🔗 On-chain ([Stellar Horizon](https://horizon.stellar.org/assets?asset_code=VELO&asset_issuer=GDM4RQUQQUVSKQA7S6EM7XBZP3FCGH4Q7CL6TABQ7B2BEJ5ERARM2M5M), 16 Nov 2026 ~8:50 AM MST) |
|---|---|
| **Price** $0.003042 | **Issued on Stellar** 23,949,595,872 VELO |
| **24h / 7d / 30d** 🟢 +0.7% / 🔴 −10.6% / −26.4% | **Holders** 43,124 trustlines |
| **Market cap** $53.4M · **FDV** $73.0M | **Circulating** 17.56B (CoinGecko) |
| **24h volume** $2.5M (Bybit $0.72M, KuCoin $0.37M, PointPay, Kraken, PancakeSwap, Gate) | **Top 10 accounts** 49.3% · top 2 multisigs 17.0% |
| **ATH** $2.29 (8 Mar 2021) · now −99.87% | **Issuer** locked (master weight 0) |
| **Pump days** 50 in the last year (largest +30.8% on 2 Oct 2026) | **In AMM pools / Soroban** 36.1M / 13.9M |

---

## 💰 Revenue — Does it make money? · 1/10 · ❌ FAIL (hard gate)

- DefiLlama's `velo-finance` record shows $1,468 of fees over 12 months and $81 over 30 days, with TVL of about $56k. There is no buyback, burn or fee share to VELO. **1 → hard-gate FAIL.**

- **Reaches holders (binary test, 16 Nov 2026 rules): No.** About $1.5k of fees in a year and no buyback, burn or fee share.

## 🏛️ Foundation & team — Who is in charge? · 5/10 · ❌ FAIL

- Velo Labs is a company founded in 2018. A conglomerate backer is reported by one secondary source only ([Unverified]). The [official site](https://www.velo.org/) describes the payments, card and tokenized-treasury products. No audited accounts were found.

## 🪙 Foundation / team holdings — How many coins do they hold? · 3/10 · ❌ FAIL

| Stellar account | VELO | % | Control |
|---|---:|---:|---|
| [GCUAZ…HBTB](https://horizon.stellar.org/accounts/GCUAZB7ELECT4IVTNXYIDL4BVTJCNBAMX7MZLV4SOQ52Y6XOFVMOHBTB) | 2.49B | 10.4% | 2-of-4 multisig. **Correction 30 Nov 2026 (MST):** not a true 2-of-4; one key (weight 2) can move the funds alone (see the 30 Nov update below) |
| [GDDHS…FLBK](https://horizon.stellar.org/accounts/GDDHS46N6OV6BE5BKYHYST6SOE5656G4RKKEVTEO6W4RCSVNWW26FLBK) | 1.57B | 6.6% | 4-of-6 multisig, no VELO payments in recent history. **Correction 30 Nov 2026 (MST):** five real keys, threshold 4; one key (weight 3) plus any one other can move the funds (see the 30 Nov update below) |
| [GDQQO…DBWSU](https://horizon.stellar.org/accounts/GDQQOTRFDRZVBOFEJAEBN775RF5XE4AR35LZ4BGMDH4JB7KI7WEDBWSU) | 1.41B | 5.9% | Single key |
| [GCKPJ…CZTVJ](https://horizon.stellar.org/accounts/GCKPJE7UD6F57HZMAAGALCSKZCJPFO2MMAHMBBKWZPEPE6MFA7MCZTVJ) | 1.36B | 5.7% | Single key; active today |
| [GBMPX…GFQK7](https://horizon.stellar.org/accounts/GBMPXKDUX366F4S4DDEBRZGWJH4U3FFQMBQI22QRCE7P2PYON5DGFQK7) | 1.27B | 5.3% | Single key |

- None of these accounts sets a home domain, and labels could not be read (see 📉 below). Several are likely exchange hot wallets. Not proven either way, so the score is capped at 3.

## 📉 Selling behavior — Do insiders sell into pumps? · 4/10 · ❌ FAIL (not proven)

- No Stellar account is publicly attributed to Velo Labs. The labelled account directory (stellar.expert) answered with HTTP 402 (payment required), so it was not used. With no team wallets identified, pump-day flows cannot be checked. **Not proven → 4.**

- **Penalty check (16 Nov 2026 rules):** not applied. **Disclosure quality:** not applicable; no team selling into a pump is proven. Pump days from Gate VELO_USDT UTC daily closes, re-run 16 Nov 2026 with scripts/pump_day_test.py (50 of 360 days); the body's earlier count used no pump-day test in the body.

## 📊 Tokenomics & supply · 4/10 · ❌ FAIL

- Hard-capped at about 23.95B on Stellar, because the issuer is locked. CoinGecko counts 17.56B as circulating, leaving about 6.4B (27%) outside the float and able to enter the market.

## 💧 Liquidity & market · 4/10 · ❌ FAIL

- $2.5M of 24h volume (4.7% of market cap), with no venue above $0.75M.

## 🧑‍💻 Product & development · 5/10 · ❌ FAIL

- [Unverified] A card launched with a partner in Aug 2026, and a Binance.US listing followed in Jul 2026 (secondary sources only). **Correction 30 Nov 2026 (MST):** the card partner is Zebec, named in official posts by both Velo and Zebec on 5 Aug 2026 (Tier A; see the 30 Nov update below). Whether the card is live and used is still not verified. The official site lists products marked "Coming in 2026".

## 🤝 Adoption & customers · 3/10 · ❌ FAIL

- No public usage numbers. DefiLlama TVL is about $56k.

## 🛡️ Security & audits · 6/10 · ✅ PASS

- The issuer is locked, with no clawback or revocation flags, so tokens cannot be minted, frozen or seized ([issuer account](https://horizon.stellar.org/accounts/GDM4RQUQQUVSKQA7S6EM7XBZP3FCGH4Q7CL6TABQ7B2BEJ5ERARM2M5M)). No exploit found. The BSC copy depends on a bridge.

## ⚖️ Regulatory · 5/10 · ❌ FAIL

- A payments and remittance focus in Southeast Asia brings licensing exposure. No enforcement found.

## 📅 Catalysts & calendar · 4/10 · ❌ FAIL

- VELO staking and Treasury-as-a-Service are promised for "Q4 2026 – 2027", with no date.

## 🚩 Red lines status

| Red line | Status |
|---|---|
| Hack / exploit | 🟢 None found |
| Team wallet → exchange during a pump | ⚪ Not proven (no attributed wallets) |
| Live mint path | 🟢 None (issuer locked) |
| Entity concentration | 🟠 49.3% in the top 10 unlabelled accounts |

## 🏷️ Attribution confidence (16 Nov 2026 rules)

*Only a verified entity label with on-chain proof, or a second independent source, can move Selling or Holdings. Unlabelled or low-confidence attributions are described but do not move a score on their own. Dual review of Selling and Holdings: not run (single scorer).*

| Address | Label | Source | Confidence | Independent corroboration | Effect on score |
|---|---|---|---|---|---|
| No Stellar account publicly attributed to Velo Labs | — | — | low | no | None: Selling not proven (4) |

## 📚 Sources

- [Tier A] Methodology update 16 Nov 2026: no new Arkham lookups; the attribution table uses evidence already cited in this report.
- [Tier A] Stellar Horizon: the asset record, the issuer account and a full crawl of holder accounts (43,124), 16 Nov 2026
- [Tier A] CoinGecko `velo`; pump days from CoinGecko 365-day closes
- [Tier A] DefiLlama `velo-finance` fees and TVL
- [Tier A] [velo.org](https://www.velo.org/)
- [Tier B] Secondary news on the card, the Binance.US listing and the roadmap (single sources, [Unverified])
- Not reached: stellar.expert account labels (HTTP 402). Arkham does not cover Stellar (16 Nov 2026); the BNB Chain copy of VELO was not looked up. **Correction 30 Nov 2026 (MST):** it has now been read on BNB Chain RPC (30B minted; see the 30 Nov update below)

## 🔗 Evidence trail

*Every link below opens the primary record (block explorer, indexer, filing or official page) for the claim. Click through to check any number yourself.*

| Claim | Evidence link(s) | Tier | Date read |
|---|---|---|---|
| Issuer locked, no further mint | [issuer account](https://horizon.stellar.org/accounts/GDM4RQUQQUVSKQA7S6EM7XBZP3FCGH4Q7CL6TABQ7B2BEJ5ERARM2M5M) | A | 16 Nov 2026 |
| 23.95B issued, 43,124 holders | [asset record](https://horizon.stellar.org/assets?asset_code=VELO&asset_issuer=GDM4RQUQQUVSKQA7S6EM7XBZP3FCGH4Q7CL6TABQ7B2BEJ5ERARM2M5M) | A | 16 Nov 2026 |
| Largest holder 2.49B, 2-of-4 multisig | [GCUAZ…HBTB](https://horizon.stellar.org/accounts/GCUAZB7ELECT4IVTNXYIDL4BVTJCNBAMX7MZLV4SOQ52Y6XOFVMOHBTB) | A | 16 Nov 2026 |
| Fees $1,468 a year | [DefiLlama](https://defillama.com/protocol/velo-finance) | A | 16 Nov 2026 |
| Circulating figure is Velo's own fixed number | [Velo endpoint](https://blockchainexplorer.velo.org/api/velo/circulating_supply) | A | 30 Nov 2026 |
| 17.56B unlocked, ~7B locked (Jul 2025) | [Velo Medium post](https://veloprotocol.medium.com/velo-token-circulating-supply-update-a42e794085fd) | A | 30 Nov 2026 |
| Signer weights of the #1 and #2 holders | [GCUAZ…HBTB](https://horizon.stellar.org/accounts/GCUAZB7ELECT4IVTNXYIDL4BVTJCNBAMX7MZLV4SOQ52Y6XOFVMOHBTB), [GDDHS…FLBK](https://horizon.stellar.org/accounts/GDDHS46N6OV6BE5BKYHYST6SOE5656G4RKKEVTEO6W4RCSVNWW26FLBK) | A | 30 Nov 2026 |
| BNB Chain copy: 30B minted | [BNB Chain contract](https://bscscan.com/token/0xf486ad071f3bee968384d2e39e2d8af0fcf6fd46#balances) | A | 30 Nov 2026 |
| Zebec named as card partner | [Zebec post](https://x.com/Zebec_HQ/status/2085014646251978843), [Velo post](https://x.com/veloprotocol/status/2085030354784813486) | A | 30 Nov 2026 |

---

## 🔎 Open items and how to close them

| # | Open item | Exactly how to close it | Cost / access |
|---|---|---|---|
| 1 | **Which top accounts are Velo Labs vs exchanges** | Look up the top accounts named in this report on stellar.expert in a signed-in browser, or ask Velo Labs. **Worked 30 Nov 2026 (MST):** 3 of the top 10 (14.2%) tie to one Velo-linked multisig group (Hypothesis), about 6 look like exchange wallets, and #3 (1.41B) is unknown. Still open: Velo confirming its wallets, and names for three unlabelled exchange wallets | Paid API / free UI |
| 2 | **Where the ~6.4B non-circulating VELO sits** | Ask CoinGecko or Velo for the excluded-address list. **Worked 30 Nov 2026 (MST):** no public list exists; the figure is Velo's own self-reported number. About 4.13B ties to the Velo-linked group (Hypothesis); about 2.3B is unmapped. Still open: Velo publishing which accounts it counts as locked | Free |
| 3 | **Why the BNB Chain copy shows 30B against Stellar's 24B** (research gap, not a score item; added 30 Nov 2026) | A primary Velo or bridge record reconciling the two supplies, and who controls the 9.65B BNB Chain wallet | Free |

---

### How scores work

- Each section is scored **0–10** from the evidence on the page. **6 or more = ✅ PASS.** Under 6 = ❌ FAIL. "Not proven" counts as a fail.
- **Overall** = weighted average: Revenue ×3, Selling behavior ×2, Holdings ×1.5, Liquidity ×1.5, every other section ×1. Overall PASS needs **6.0 or more**.
- **Hard gates:** if Revenue or Selling behavior scores **3 or below**, the overall verdict is ❌ FAIL regardless of the average.
- **Pump day** = a daily close at least 10% above the close five days earlier. A team, foundation or treasury wallet selling (or funding a wallet that sells) on a pump day, without disclosure, fails Selling behavior.
- Sources: [Tier A] = primary (chain reads, official docs, filings, the DEX's own API). A fact needs 1 Tier A or 2 Tier B, or it is marked [Unverified]. Unknowns say "Not found" and what would answer them.

- Research only. Not investment advice.

---

## Open items 1 and 2, 30 Nov 2026 (MST) — reported only; score stays 3.6 FAIL

This update does **not** change the v3 score (3.6), the ❌ FAIL badge, any section score, the gates, the formula, or `revenue_reaches_holders` ("no"). Approved by Madman on 30 Nov 2026. The 16 Nov numbers above are left as they were; where a 16 Nov wording was wrong, it carries a **Correction 30 Nov 2026 (MST)** mark in place.

How to read the labels: **Primary** = read directly from Stellar Horizon, BNB Chain RPC, or Velo's own site or endpoint. **Third-party label (lead)** = a name from the stellar.expert public directory or explorer pages; a lead, not proof. **Hypothesis (Unverified)** = our reading of on-chain patterns. Balances are from a full Stellar Horizon crawl (43,372 holder accounts) at about 6:20 AM MST on 30 Nov 2026. Free sources only: no paid tools, no sign-ins.

### Open item 2: where the ~6.44B "not circulating" VELO sits

- **Market data (Primary, CoinGecko API, about 6:13 AM MST, 30 Nov 2026):** 17,563,876,115 circulating out of 23,999,624,087 total, so **6,435,747,972 (26.8%) not circulating**. Price $0.00249. The circulating number is the same as on 16 Nov.
- **Where that number comes from (Primary):** it is Velo's own figure, not a count CoinGecko builds from addresses. Velo's endpoint [`blockchainexplorer.velo.org/api/velo/circulating_supply`](https://blockchainexplorer.velo.org/api/velo/circulating_supply) returns the fixed number 17,563,876,115. CoinMarketCap reads the same endpoint and tags it "self reported". **There is no public list of excluded addresses.**
- **It has not moved since July 2025 (Primary):** Velo's [Medium post of 29 Jul 2025](https://veloprotocol.medium.com/velo-token-circulating-supply-update-a42e794085fd) says 17.56B is unlocked and about 7B is locked, including a delayed founder and team allocation. [velo.org/token](https://www.velo.org/token) still shows 17.56B of 24B. So the 6.44B is Velo's declared number. Velo has never said which accounts it treats as locked.

**On-chain mapping (Hypothesis, Unverified): about 4.13B can be tied to one group of linked accounts. About 2.3B can't be placed.**

1. **The genesis multisig family, about 1,804.5M today.** Eight Stellar accounts share one identical signer set: `GB6VH2YT…`, `GC4VSC2P…`, `GCT4KWRF…` (weight 3), `GCVO3NM7…` and `GDY2MY7B…`, with a threshold of 4. They were created about two weeks before VELO's first transaction on 28 Sep 2020; GDDHS was created at 11:04 PM MST on 14 Sep 2020, in the same second as GBJQW. Nothing on-chain names Velo Labs.

   | Account | VELO now |
   |---|---:|
   | [GDDHS…FLBK](https://horizon.stellar.org/accounts/GDDHS46N6OV6BE5BKYHYST6SOE5656G4RKKEVTEO6W4RCSVNWW26FLBK) (#2 holder) | 1,574.57M |
   | [GBJQW…AN5TM](https://horizon.stellar.org/accounts/GBJQWJPBFJ65TGHCVM2A2WOGLL2ITUBH7LXEMLQ4SEW5BYUCUTGAN5TM) | 153.24M |
   | [GCOHP…K5676](https://horizon.stellar.org/accounts/GCOHPZXIPJYWUGUWXJANT5I3WXDXPLCFJ5BPUHM4QBTQLRULAOFK5676) | 38.26M |
   | [GBQAJ…ZUS7](https://horizon.stellar.org/accounts/GBQAJEBOYKYON4JROVDOVXHERLVO46WZFSAOYLWMCPKQD4P6YMF5ZUS7) | 34.03M |
   | [GBCQ5…5GHNW](https://horizon.stellar.org/accounts/GBCQ5XXDVFLSN6EF2LBMQ5EWSHPAU7XT6XU35TD67ASO5LFQWGN5GHNW) | 4.35M |
   | [GD6AE…EBO2T](https://horizon.stellar.org/accounts/GD6AEVTEK6JMOYVMH74BNXSBDCBVST33BYCMZMKUTFRTSV6AGDLEBO2T) | 0.03M |
   | [GBI2K…GPH7F](https://horizon.stellar.org/accounts/GBI2KWA7K4MLEDME3OH3FJINUQ4ECXX56UURNOPP5PN4OPCXYSLGPH7F), [GCWUI…Y4SCN](https://horizon.stellar.org/accounts/GCWUILSRYQ4HRNEKWKHREGQ2GY7VGSH7CVO7HF3RI3D36WH6AFBY4SCN) | 0 each |

2. **What left the family (on-chain, from [GBJQW…AN5TM's public history on stellar.expert](https://stellar.expert/explorer/public/account/GBJQWJPBFJ65TGHCVM2A2WOGLL2ITUBH7LXEMLQ4SEW5BYUCUTGAN5TM); dates as shown there, UTC):**
   - 24 Apr 2025: 200M to GBMPX
   - 20 May 2025: 50M + 78M to GBMPX
   - 12 Jun 2025: 479,999,979.96 to GDC6U
   - 15 Jun 2025: 47,999,997.89 to GDC6U

   About 856M in all, a few weeks before Velo's 29 Jul 2025 circulating-supply post.
3. **Where it sits now:**
   - [GBMPX…GFQK7](https://horizon.stellar.org/accounts/GBMPXKDUX366F4S4DDEBRZGWJH4U3FFQMBQI22QRCE7P2PYON5DGFQK7): **1,269.49M**. No VELO outflows of any size (0.01 VELO of dust only).
   - [GDC6U…KTR3Q](https://horizon.stellar.org/accounts/GDC6UKBNH5KOYYYDYEJV5NASIS5SFW7LCAOQSC4RLBUMQ7PSKOYKTR3Q): **556.28M**.
   - **The 500M split.** On 29 Dec 2025 at 7:49 PM MST, GDC6U sent 500M to [GCNLF…MQMSW](https://horizon.stellar.org/accounts/GCNLFLZ5QYM7JGGYXNOTQGMKCNUCNDBWLK74TE26W3T5BCV3DQTMQMSW). By 11:59 PM MST that night it had split them into five 100M accounts. About 11:31–11:37 PM MST on 30 Dec 2025, each of those sent 50M onward. Ten fresh accounts now hold **50M each (500M)**, unchanged in the 30 Nov crawl:
     [GCDYP…T5HMJP](https://horizon.stellar.org/accounts/GCDYPKMF6DO2QJJLDFC7I6R25FD2DQF43ITB6KNVJVH4NO33FDT5HMJP) ·
     [GDPZI…UYV6R4U](https://horizon.stellar.org/accounts/GDPZIYN7T3KZBMCEJ2HMM3AWJELC2KFGRBKDBJ53MME4SJHBMUYV6R4U) ·
     [GANL6…Z6R67HA](https://horizon.stellar.org/accounts/GANL6SWGUDBWHY72JVFUJCFVLABWRTZC6PGGOZ6Z2BCGAHDXHZ6R67HA) ·
     [GA66N…AXWAGT](https://horizon.stellar.org/accounts/GA66NL7RIINA5WQVJEWBMWHDAZL4YNLNT4FB4LHDWOGEKPI4NAAXWAGT) ·
     [GBCQC…NMAN4P](https://horizon.stellar.org/accounts/GBCQCWARV5BSKSWRVUN5Y3QROLJKBBLLQK7VCS3GDQOHACYNR4NMAN4P) ·
     [GACGA…DOD4IL](https://horizon.stellar.org/accounts/GACGAUZPI5DYLPEDAGWIDMKQLI3MTVNNAMVKESSO5RYRPDNGLEDOD4IL) ·
     [GBEKZ…ETEVE5K](https://horizon.stellar.org/accounts/GBEKZC3HWDCSCKREE2LLD42E3SBQKKVBSJ6GXXI5RV6C3SFOTETEVE5K) ·
     [GCVAQ…4EFFZYK](https://horizon.stellar.org/accounts/GCVAQDJJGY6X2JPASPCMCUYV3BTNWIV4PGHKPYBC5U3VEHMLM4EFFZYK) ·
     [GDIU6…AGRD2AB](https://horizon.stellar.org/accounts/GDIU6FZHUKVWAZ4XVZ3JSODBLP2Z6YXVSDFKP7WLWLOTRRMJMAGRD2AB) ·
     [GD5NR…RIRZGA57](https://horizon.stellar.org/accounts/GD5NR6IEBVLTC2OOP7J77YFHPICLF4U3KYYX3O3EKI4TIHCGRIRZGA57)
4. **Total tied to the group: about 4,130M** (1,804.5M family + 1,269.5M GBMPX + 556.3M GDC6U + 500M in the ten accounts). That leaves **about 2.3B of the 6.44B unmapped**. It could sit in other unlabelled accounts or in exchange custody, or Velo's 6.44B may be a ledger figure rather than tokens actually set aside on-chain.

**Caveats, read before relying on the 4.13B:**
- GBMPX holds far more (1,269M) than the 328M it visibly got from the family. GDC6U also has other inflows and outflows besides the June 2025 receipts, so its 556M is not simply what is left of those two transfers. The 4.13B counts whole balances of linked accounts, not only tokens traced from the family.
- GBMPX, GDC6U and the ten 50M accounts are **ordinary single-key accounts**. Whoever holds each key can spend from it at any time; nothing on-chain locks them. Velo's circulating figure still does not count them as circulating (it has not changed since July 2025). Either Velo treats single-key wallets as "locked", or these tokens were already counted. Velo has not said which.

### Open item 1: who the top 10 accounts are

The top 10 hold **49.0%** of supply today (49.3% on 16 Nov). None of them sets a home domain or a stellar.toml. Velo publishes no treasury addresses. "Velo-linked" below means tied by signers or by direct flows to the genesis family above; it is a Hypothesis, not a name Velo has confirmed.

| # | Account | VELO now | % | Best read | Confidence |
|---|---|---:|---:|---|---|
| 1 | [GCUAZ…HBTB](https://horizon.stellar.org/accounts/GCUAZB7ELECT4IVTNXYIDL4BVTJCNBAMX7MZLV4SOQ52Y6XOFVMOHBTB) | 2,569.5M | 10.71% | Exchange cold wallet, exchange not identified. It only moves funds with a set of vanity hot wallets (`GCXZ…`). Its creation lineage leads back to an account stellar.expert labels "KuCoin Withdrawals" (third-party label, lead only) | Exchange: Medium. KuCoin: Low |
| 2 | [GDDHS…FLBK](https://horizon.stellar.org/accounts/GDDHS46N6OV6BE5BKYHYST6SOE5656G4RKKEVTEO6W4RCSVNWW26FLBK) | 1,574.6M | 6.56% | Velo-linked genesis multisig (Hypothesis). No VELO outflow in its visible history | Medium (structure). No primary naming |
| 3 | [GDQQO…DBWSU](https://horizon.stellar.org/accounts/GDQQOTRFDRZVBOFEJAEBN775RF5XE4AR35LZ4BGMDH4JB7KI7WEDBWSU) | 1,411.6M | 5.88% | One holder trading through a single Binance account, always with the same memo (241111072). Looks like a market maker, OTC desk or fund. No link to Velo found (Hypothesis) | Low |
| 4 | [GCKPJ…CZTVJ](https://horizon.stellar.org/accounts/GCKPJE7UD6F57HZMAAGALCSKZCJPFO2MMAHMBBKWZPEPE6MFA7MCZTVJ) | 1,283.7M | 5.35% | Exchange cold wallet, possibly OKX. Created by an account stellar.expert labels "OKEX", and its hot wallet carries a public FIO handle ending `@okex` (both third-party leads) | Exchange: Medium. OKX: Low |
| 5 | [GBMPX…GFQK7](https://horizon.stellar.org/accounts/GBMPXKDUX366F4S4DDEBRZGWJH4U3FFQMBQI22QRCE7P2PYON5DGFQK7) | 1,269.5M | 5.29% | Velo-linked, never sold (Hypothesis) | Medium |
| 6 | [GBJDV…PZ3O](https://horizon.stellar.org/accounts/GBJDVTWUXRNDK35X7A6XYHB2XYXEM7XRH776KK6VYOYY5JL2PJCZPZ3O) | 1,169.7M | 4.87% | Uphold cold wallet (stellar.expert directory label "Uphold Coldwallet") | Medium, third-party label |
| 7 | [GB33O…JREW](https://horizon.stellar.org/accounts/GB33O7V4PSLEV5Y725V3CBCM4WPW6YYJIDA27YUYRKA76LK2ZBNMJREW) | 851.2M | 3.55% | Exchange deposit pattern (thousands of payments, many numeric memos), possibly Crypto.com: created by an account stellar.expert labels "CryptoCom" (third-party lead). Being created by an exchange withdrawal is a weak signal on its own: exchange customers do that too | Exchange: Medium. Crypto.com: Low |
| 8 | [GDC6U…KTR3Q](https://horizon.stellar.org/accounts/GDC6UKBNH5KOYYYDYEJV5NASIS5SFW7LCAOQSC4RLBUMQ7PSKOYKTR3Q) | 556.3M | 2.32% | Velo-linked; source of the 500M split (Hypothesis) | Medium |
| 9 | [GB3US…7HP5](https://horizon.stellar.org/accounts/GB3USMOIHL5EZWBP3UWC3BJEQWNVWT7S44PJAAVYBOQBOJO7IRPC7HP5) | 550.1M | 2.29% | Exchange hot wallet, exchange not identified | Medium |
| 10 | [GBC6N…RINW](https://horizon.stellar.org/accounts/GBC6NRTTQLRCABQHIR5J4R4YDJWFWRAO4ZRQIM2SVI5GSIZ2HZ42RINW) | 534.1M | 2.23% | Gate (stellar.expert directory label "GateIO") | Medium, third-party label |

For context, #11 [GCDBX…W7VS](https://horizon.stellar.org/accounts/GCDBX7GTQWJFTAJCJUGV4KXJZE6Q527YRLW75GYDJ2ODSVBOXCS4W7VS) holds 513.1M and is MEXC (stellar.expert directory label; the account requires a memo on deposits).

Bottom line on item 1: about 3 of the top 10 (#2, #5, #8, together 14.2%) tie to the Velo-linked group, about 6 look like exchange wallets (Uphold and Gate by third-party directory label; the other four unnamed or with weak leads only), and the third-largest holder is unknown. The 16 Nov caution still holds: no one has confirmed which wallets are Velo's.

### Signer-weight corrections to the 16 Nov holdings table (Primary, Horizon account records)

- **GCUAZ…HBTB was called a 2-of-4 multisig. It is not a true 2-of-4.** Its thresholds are 2, with four signer slots: the account's own key has weight 0, `GA4XOKW2…` has weight 2, and two other keys have weight 1 each. So `GA4XOKW2…` can move the funds **alone**, and the two weight-1 keys together can also move them.
- **GDDHS…FLBK was called a 4-of-6 multisig.** Its threshold is 4 with six signer slots, but the account's own key has weight 0, so there are five real keys. `GCT4KWRF…` has weight 3 and the other four have weight 1. The funds can move with `GCT4KWRF…` plus any one other key, or with all four weight-1 keys. The other seven family accounts use the same signer set.
- The holdings score stays **3**.

### BNB Chain copy: 30B minted, not 24B (Primary, BNB Chain RPC, about 6:32 AM MST, 30 Nov 2026)

The 16 Nov report said the BNB Chain copy was not looked up. It has now been read directly from the contract [`0xf486ad071f3bee968384d2e39e2d8af0fcf6fd46`](https://bscscan.com/token/0xf486ad071f3bee968384d2e39e2d8af0fcf6fd46#balances):

- `totalSupply()` = **30,000,000,000 VELO** (18 decimals). That is not a 1:1 copy of the 24B on Stellar.
- [`0x…dead`](https://bscscan.com/token/0xf486ad071f3bee968384d2e39e2d8af0fcf6fd46?a=0x000000000000000000000000000000000000dead) holds **6,000,001,091** (20%, effectively burned). That fits a past burn of about 6B, but we have not found a primary record that reconciles the BNB Chain supply with the 24B total.
- [`0xeb5c4ecbbe18972a3fdcf3c5c23040b1fac14efd`](https://bscscan.com/token/0xf486ad071f3bee968384d2e39e2d8af0fcf6fd46?a=0xeb5c4ecbbe18972a3fdcf3c5c23040b1fac14efd) holds **9,649,900,603 (32.2%)**.
- [`0x0e109cd6f66708d67635aa819e30129323bc6e6e`](https://bscscan.com/token/0xf486ad071f3bee968384d2e39e2d8af0fcf6fd46?a=0x0e109cd6f66708d67635aa819e30129323bc6e6e) holds **1,823,080,517 (6.1%)**.
- Both large holders are ordinary wallets, not contracts (no contract code at either address). Who controls them is not known.
- The top-holder list came from Binplorer (third party); every balance above was re-read with `balanceOf` on a public BNB Chain RPC.
- This is a finding, not a score change. How the BNB Chain supply ties to the 24B total is not explained anywhere we found.

### DefiLlama `velo-finance`: right project, but only one small product (Primary)

- `velo-finance` is **Velo Labs' own DEX on BNB Chain** at [velofinance.io](https://velofinance.io/). [velo.org](https://www.velo.org/) links to it in its Products menu and footer as "Velo Finance". It is not Velodrome.
- [DefiLlama](https://defillama.com/protocol/velo-finance) today: fees **$117 over 30 days, $1,347 over 1 year, $8,558 all-time**; TVL about **$49.7k**. The 16 Nov figures ($81 / $1,468, TVL ~$56k) were a different point in the rolling window; they are left as published.
- This covers only that DeFi product. Velo's payments, card and Orbit businesses publish no fee data at all. So the ~$1.5k does **not** prove the whole company earns nothing. It shows that this product earns almost nothing and that the token still has no buyback, burn or fee share. The revenue score stays **1** and the hard gate still fails.

### Card partner: Zebec, named in official posts

The 16 Nov Product line said "[Unverified] A card launched with a partner in Aug 2026". Both companies' official X accounts name the partner:

- [Zebec Network (@Zebec_HQ), 5 Aug 2026, 7:46 AM MST](https://x.com/Zebec_HQ/status/2085014646251978843): "@veloprotocol has selected Zebec as its exclusive card partner to launch a Velo-branded card experience". It lists USDT and USDC funding on BNB Chain, Ethereum and Tron, and topping up the card with $VELO.
- [Velo Official (@veloprotocol), 5 Aug 2026, 8:49 AM MST](https://x.com/veloprotocol/status/2085030354784813486), quoting that post: "Together with @Zebec_HQ, we're bringing the Velo Card to market".

These are Tier A for **who the partner is**. They announce the partnership; they do not show that the card is live, how many cards exist, or any revenue reaching VELO holders. The product score stays **5**.

### Still unknown (open items 1 and 2 stay open)

- **Who controls the genesis multisig.** No home domain or stellar.toml, and Velo publishes no addresses. VELO's 2020 issuance is older than the history free Horizon servers keep (from 18 Oct 2025), and stellar.expert's full-history API is paid (HTTP 402).
- **Which exchanges run** GCUAZ…HBTB (and its `GCXZ…` hot wallets), GCKPJ…CZTVJ (and its `GDFP…` hot wallets), and GB3US…7HP5.
- **Who owns GDQQO…DBWSU** (1.41B).
- **Where the other ~2.3B** of "not circulating" VELO sits.
- **Why BNB Chain shows 30B** against Stellar's 24B.
- What would close them: Velo publishing its locked and treasury addresses (or CoinGecko/CoinMarketCap getting an address-based list), and exchanges confirming their cold wallets.

*Research only. Not investment advice.*
