---
ticker: ONDO
name: Ondo
chain: ethereum
contract: "0xfAbA6f8e4a5E8Ab82F62fe7C39859FA577269BE3"
overall_score: 4.7
overall_verdict: FAIL
section_scores:
  revenue: 3
  foundation_team: 4
  insider_holdings: 3
  selling_behavior: 4
  tokenomics_supply: 2
  liquidity_market: 9
  product_development: 7
  adoption_customers: 7
  security_audits: 6
  regulatory: 7
  catalysts: 3
gates_failed: [revenue]
red_lines:
  one_hop_sale_status: not_proven
  hack_exploit: none
  mint_role_used: not_used_still_possible
  control_dispute_at_company: active_litigation
  admin_safe_funds_to_exchange: "yes (100.5M ONDO via Safe 0xEA57 into 5 Coinbase deposit addresses, 27 Aug – 13 Oct 2026; 18.2M on the 21 Sep pump day; undisclosed)"
methodology_effective: 2026-11-16
revenue_reaches_holders: "no"
revenue_mechanism: "The token is a governance coupon with no cash flow from Ondo's products."
pump_day_price_source: "Gate ONDO_USDT UTC daily closes, re-run 17 Nov 2026 with scripts/pump_day_test.py (51 of 361 days)"
pump_day_disclosure_quality: not_applicable
pump_day_undisclosed_penalty_applied: false
dual_review: not_run
attributions:
  - address: "0xea5785e1727de2ba2cefd102cb2dd91e018675e1"
    label: "Safe funded only by Ondo's admin Safe"
    confidence: high
    independent_corroboration: true
    basis: "Etherscan funding (on-chain)"
price_usd: 0.3115
price_source: "CoinGecko, 14 Nov 2026 9:08 AM MST"
last_updated: 2026-11-17
layout_version: 3
---

## 🧾 QUICK REVIEW CARD

### ONDO · Overall grade **4.7 / 10 · ❌ FAIL**

**Summary:** Ondo the company runs billions in real tokenized products. ONDO the token earns none of it, has a live mint role, and half the supply sits in one 4-of-7 Safe with no on-chain lock. New: a Safe funded only by that admin Safe sent 100.5M ONDO into Coinbase deposit addresses in Aug–Oct 2026, one batch on a pump day, with no disclosure.

**🚨 Top warning (red line):** Ondo's admin Safe funded Safe [`0xEA57…75e1`](https://etherscan.io/address/0xEA5785e1727DE2Ba2CEfd102Cb2Dd91E018675e1), which sent **100.5M ONDO (≈ $43.7M) into five Coinbase deposit addresses** between 27 Aug and 13 Oct 2026, including **18.2M ONDO on the 21 Sep pump day (+31.7%)**. Nothing was disclosed. Check it yourself: [pump-day send](https://etherscan.io/tx/0x13df98ebcd46cb359d06022a5ae2631780a5e532e36fef7dd35c8546d3fb13f7) · [sweep into Coinbase 10](https://etherscan.io/tx/0xcb2612aa97f6b20693de46c4df4220468a0f0c8328bbf13858d69b616741dd9f) · [0xEA57… on Etherscan](https://etherscan.io/address/0xEA5785e1727DE2Ba2CEfd102Cb2Dd91E018675e1) · [0xEA57… on Arkham](https://intel.arkm.com/explorer/address/0xEA5785e1727DE2Ba2CEfd102Cb2Dd91E018675e1) · [deposit address on Arkham (“Coinbase Deposit”)](https://intel.arkm.com/explorer/address/0x8119e9ffc2aca20b8a121792fe21149c1b7d1f46). Every transfer is linked in the 🔗 Evidence trail below.

**Sections passed: 5 of 11**

| Section | Score | Result |
|---|:---:|:---:|
| 💰 Revenue | 3/10 | ❌ FAIL |
| 🏛️ Foundation & team | 4/10 | ❌ FAIL |
| 🪙 Foundation / team holdings | 3/10 | ❌ FAIL |
| 📉 Selling behavior | 4/10 | ❌ FAIL |
| 📊 Tokenomics & supply | 2/10 | ❌ FAIL |
| 💧 Liquidity & market | 9/10 | ✅ PASS |
| 🧑‍💻 Product & development | 7/10 | ✅ PASS |
| 🤝 Adoption & customers | 7/10 | ✅ PASS |
| 🛡️ Security & audits | 6/10 | ✅ PASS |
| ⚖️ Regulatory | 7/10 | ✅ PASS |
| 📅 Catalysts & calendar | 3/10 | ❌ FAIL |

*Pass = 6 or more out of 10. Full details for every section follow below.*

---


# 🪪 ONDO · Ondo · 4.7 / 10 · ❌ FAIL

> **One line:** Ondo the company runs billions in real tokenized products. ONDO the token earns none of it, has a live mint role, and half the supply sits in one 4-of-7 Safe with no on-chain lock. New: a Safe funded only by that admin Safe sent 100.5M ONDO into Coinbase deposit addresses in Aug–Oct 2026, one batch on a pump day, with no disclosure.

| 📊 Market (CoinGecko, 14 Nov 2026 9:08 AM MST) | 🔗 On-chain (Ethereum, 10 Oct 2026) |
|---|---|
| **Price** $0.3115 | **Token** [`0xfAbA…9BE3`](https://etherscan.io/address/0xfAbA6f8e4a5E8Ab82F62fe7C39859FA577269BE3) "Ondo", Solidity 0.8.3, not a proxy |
| **24h / 7d / 30d** 🔴 −9.2% / −13.9% / −29.5% | **Supply** 10,000,000,000 (no mint used yet) |
| **Market cap** $1.52B · **FDV** $3.12B | **Admin Safe (4 of 7)** [`0x677F…A1A1`](https://etherscan.io/address/0x677FD4Ed8aE623f2f625DEB2D64F2070E46cA1A1) 5,179,207,574 (51.8%, 15 Nov) |
| **24h volume** $95.8M | **Roles on Safe** `DEFAULT_ADMIN`, `MINTER`, `TRANSFER` since 28 Apr 2022 |
| **ATH** $2.14 (15 Dec 2024) · now −85% | **Circulating (CoinGecko)** 4.87B |

---

## 💰 Revenue — Does it make money? · 3/10 · ❌ FAIL

| Metric | Value | Source |
|---|---:|---|
| 30-day fees (product side) | $7,933,472 | [Tier A] DefiLlama `ondo-yield-assets`, `ondo-global-markets`, `ondo-perps` |
| 30-day revenue to protocol/token | **$0** | [Tier A] DefiLlama |
| All-time fees | $97,351,480 | [Tier A] DefiLlama |
| USDY TVL | $2.40B (152.85% collateralised) | [Tier A] ondo.finance, 3 Nov 2026 |
| OUSG | $317.7M (BUIDL, SWEEP, BENJI, FYOXX) | [Tier A] ondo.finance |
| Ondo Global Markets (stocks) | $1.35B, 470+ assets | [Tier A] ondo.finance |
| Token's claim | "The governance token for the Ondo DAO and Flux Finance." **No contractual claim** on Ondo Finance Inc. revenue or equity | [Tier A] docs.ondo.foundation |
| Company revenue | No audited financials | [Unverified] |

**What it means:** The business clearly makes money. The token is a governance coupon with no cash flow. Real Rails: "TOKEN EARNS NOTHING."

- **Reaches holders (binary test, 16 Nov 2026 rules): No.** The token is a governance coupon with no cash flow from Ondo's products.

## 🏛️ Foundation & team — Who is in charge? · 4/10 · ❌ FAIL

| Item | Finding | Source |
|---|---|---|
| Token steward | Ondo Foundation — filings not checked | [Unverified] |
| Operating company | Ondo Finance Inc. (Delaware) | [Tier A] court docket |
| Founder | Nathan Allman, founder — verified as executive officer on SEC Form D (Ondo I LP, CIK 0001957431, filed 19 Jan 2024). He died on 25 May 2026. **Ian De Bode** was named CEO the same day | [Tier A] EDGAR (founder); [Tier B] The Block and CoinDesk coverage of Ondo's 25 May 2026 announcement (issuer LinkedIn / X post not re-opened this pass) |
| Founder status | Died 25 May 2026; Ian De Bode named CEO that day | [Tier B] The Block and CoinDesk, reporting Ondo's 25 May 2026 announcement. Issuer primary post not re-opened this pass |
| Litigation | *Kathleen C. Allman v. Ondo Finance Inc.*, Del. Ch. C.A. No. 2026-0978, filed 24 Jul 2026, ACTIVE (Chancellor McCormick) | [Tier A] Delaware CourtConnect |
| Token admin | 4-of-7 Safe [`0x677FD4Ed8aE623f2f625DEB2D64F2070E46cA1A1`](https://etherscan.io/address/0x677FD4Ed8aE623f2f625DEB2D64F2070E46cA1A1) ([Arkham](https://intel.arkm.com/explorer/address/0x677FD4Ed8aE623f2f625DEB2D64F2070E46cA1A1)) — signers not publicly named. Arkham: "Ondo Finance: Gnosis Safe Proxy", inside its "Ondo Finance" entity (2.0K addresses, ~$1.59B, almost all this Safe's ONDO) | [Tier A] chain · [Tier B] Arkham, read 15 Nov 2026 ~11:00 AM MST (signed-in account) |
| Regulated subsidiaries | Ondo Capital Management (SEC RIA); Ondo USDY LLC (FinCEN MSB); acquired Oasis Pro (BD, ATS, TA) | [Tier A] SEC/FinCEN · [Tier A] Ondo |

**What it means:** Who controls the company is in court, and who signs for half the token supply is not public.

## 🪙 Foundation / team holdings — How many coins do they hold? · 3/10 · ❌ FAIL

| Wallet | ONDO | % of 10B | Locked? |
|---|---:|---:|---|
| Admin Safe [`0x677F…A1A1`](https://etherscan.io/address/0x677FD4Ed8aE623f2f625DEB2D64F2070E46cA1A1) · [Arkham](https://intel.arkm.com/explorer/address/0x677FD4Ed8aE623f2f625DEB2D64F2070E46cA1A1) (Nansen: "Ondo Finance: Multisig 2"; Arkham: "Ondo Finance: Gnosis Safe Proxy". Two Tier B labels, so **verified Ondo**) | 5,179,207,574 (15 Nov) | 51.8% | 🔓 **Plain balance** — LinearTimelock does not apply |
| Safe [`0xEA5785e1727DE2Ba2CEfd102Cb2Dd91E018675e1`](https://etherscan.io/address/0xEA5785e1727DE2Ba2CEfd102Cb2Dd91E018675e1) · [Arkham](https://intel.arkm.com/explorer/address/0xEA5785e1727DE2Ba2CEfd102Cb2Dd91E018675e1) (received 125M on 22 Apr, then 150M each on 11 May, 22 Jun, 21 Aug and 23 Sep 2026, all from the admin Safe: [22 Apr 125M](https://etherscan.io/tx/0x95b3e7409ba22bbac9e7157114ab83a8491d70a25dcaaecd2e9cd876784d9070) · [11 May 150M](https://etherscan.io/tx/0xe53c865f6e9fe67c1ece9a5edbd72696541e7011955c5f1ff6281ae3c01229c5) · [22 Jun 150M](https://etherscan.io/tx/0x33cca98b95a4141495fc7ae7d483e2472b7699e27ee528e265f22505e113d19b) · [21 Aug 150M](https://etherscan.io/tx/0xf84d62650ccacd6e4e98841fe86c1f961d984957873dc07f96610c206f8ae3d8) · [23 Sep 150M](https://etherscan.io/tx/0xaf248808b0611bc75d73db9d36f9c48be12144610aee61026471a7d732491256)) | 725,000,000 received; 687.5M paid out in 33 sends of ≥1M; **36,007,902 left** (15 Nov). Arkham: no entity name | 7.25% | 🔓 |
| Safe [`0x524083970c7a1e62fbaa61d38781f87a4f191fd0`](https://etherscan.io/address/0x524083970c7a1e62fbaa61d38781f87a4f191fd0) · [Arkham](https://intel.arkm.com/explorer/address/0x524083970c7a1e62fbaa61d38781f87a4f191fd0) (received 2025 – Jan 2026) | 1,548,000,000 received, then distributed; ~238K left. Arkham: no entity name | 15.48% | 🔓 |
| Safe [`0xD2e6E930E25456fFcD4Df0124563cC334F3284f4`](https://etherscan.io/address/0xD2e6E930E25456fFcD4Df0124563cC334F3284f4) | Nansen "Smart Account by Safe" | — | traced |

**What it means:** Over half the supply can be moved by four signatures today, despite the "January 2027 unlock" story.

## 📉 Selling behavior — Do insiders sell into pumps? · 4/10 · ❌ FAIL

| Test | Result | Source |
|---|---|---|
| Admin Safe outflows | **825M is a partial window:** 725M → `0xEA5785E1…` and 100M → `0x52408397…` in the traced 2026 window. The holdings table shows `0x5240…` received **1,548,000,000** across 2025 – Jan 2026, so 825M is not the lifetime total. **Correction (15 Nov):** the earlier line "neither forwarded to an exchange within one hop" was wrong. `0xEA57…` sent ONDO straight into five Coinbase deposit addresses (table below) | [Tier A] chain |
| Nansen 7-day exchange net flow | −$4.43M (net out of exchanges) | [Tier B] Nansen |
| Nansen 7-day smart-trader net flow | −$128,705 | [Tier B] Nansen |
| Top exchange-holder balance | 731.4M (+7.27M in 7 days) | [Tier B] Nansen |
| Pump-window test on `0xEA57…` sends (new) | **11 of its 33 sends of ≥1M** (22 Apr – 13 Oct 2026) fell on pump days, vs ~6 expected by chance (38 of 208 days since 22 Apr were pump days). Most went to other Safes whose owners are unknown | [Tier A] Etherscan v2 `tokentx` + CoinGecko daily closes |

**`0xEA57…` → Coinbase (new, 15 Nov).** Arkham labels all five receivers "Coinbase Deposit". On-chain, each one got a 1-ONDO test from wallet `0xd6471797…b176` (which test-pays every recipient of this Safe shortly before the Safe pays), then the main send, then forwarded everything to Etherscan's "Coinbase 10" hot wallet [`0xA9D1e08C…3E43`](https://etherscan.io/address/0xA9D1e08C7793af67e9d92fe308d5697FB81d3E43) within 3–4 minutes. Test-payer: [`0xd6471797…b176`](https://etherscan.io/address/0xd64717976a3416e5add4c9740a96b90763b8b176). That is how exchange deposit addresses behave.

| Date (UTC) | Coinbase deposit address (explorer · label) | ONDO | ≈ USD at that day's close | 5-day change | Pump? | Send → sweep to Coinbase 10 |
|---|---|---:|---:|---:|---|---|
| 27 Aug 2026 15:38 | [`0x9532fc43…91d0`](https://etherscan.io/address/0x9532fc43f31a21b709f61c10413d875703da91d0) ([Arkham](https://intel.arkm.com/explorer/address/0x9532fc43f31a21b709f61c10413d875703da91d0)) | 22,857,892 | ≈ $8.6M | −5.5% | ❌ No | [tx `0xbb656309…`](https://etherscan.io/tx/0xbb656309edb5acdfe0e5694b20b3cf4b04cb50252d9df9dae81479ce9b1fc6ca) → sweep [tx `0xa4a0211e…`](https://etherscan.io/tx/0xa4a0211e989888dd183dca5c73b891b0b328d876c7fc4321cd203c84f716237f) |
| 9 Sep 2026 15:02 | [`0x48576f7b…e7ff`](https://etherscan.io/address/0x48576f7bccebf15381a4a11a42b277bbb8b4e7ff) ([Arkham](https://intel.arkm.com/explorer/address/0x48576f7bccebf15381a4a11a42b277bbb8b4e7ff)) | 15,055,000 | ≈ $5.6M | +3.3% | ❌ No | [tx `0x1a1d988d…`](https://etherscan.io/tx/0x1a1d988d01373fa49d9dd843e7f53cf0205255538011417387b1ee95d4a74818) → sweep [tx `0xfe18e591…`](https://etherscan.io/tx/0xfe18e59112479e1b21936c51cc16464979f2b24f20e83451a83ba9839ddada4c) |
| **21 Sep 2026 14:03** | [`0x8119e9ff…1f46`](https://etherscan.io/address/0x8119e9ffc2aca20b8a121792fe21149c1b7d1f46) ([Arkham](https://intel.arkm.com/explorer/address/0x8119e9ffc2aca20b8a121792fe21149c1b7d1f46)) | **18,196,018** | **≈ $7.9M** | **+31.7%** | 🔴 **Yes** | [tx `0x13df98eb…`](https://etherscan.io/tx/0x13df98ebcd46cb359d06022a5ae2631780a5e532e36fef7dd35c8546d3fb13f7) → sweep [tx `0xcb2612aa…`](https://etherscan.io/tx/0xcb2612aa97f6b20693de46c4df4220468a0f0c8328bbf13858d69b616741dd9f) |
| 30 Sep 2026 15:06 | [`0xfca06e6d…6175`](https://etherscan.io/address/0xfca06e6de9e8259342cff142e1e3821da8ed6175) ([Arkham](https://intel.arkm.com/explorer/address/0xfca06e6de9e8259342cff142e1e3821da8ed6175)) | 23,786,466 | ≈ $11.9M | −3.8% | ❌ No | [tx `0xfd53e492…`](https://etherscan.io/tx/0xfd53e492a7e5e2f9b67ee25ce9c3dbed4597c2b83815e90b1dc2d181d4b57831) → sweep [tx `0xbfe030e3…`](https://etherscan.io/tx/0xbfe030e3f9c01bcf68ba5e5ea85cda7f0462a7e569efe2a35676e91959e14b31) |
| 13 Oct 2026 15:21 | [`0x2b47bca4…60f9`](https://etherscan.io/address/0x2b47bca4fa2e744231727ad9b8245f285ab760f9) ([Arkham](https://intel.arkm.com/explorer/address/0x2b47bca4fa2e744231727ad9b8245f285ab760f9)) | 20,602,074 | ≈ $9.7M | −0.2% | ❌ No | [tx `0xcc47888e…`](https://etherscan.io/tx/0xcc47888e5f6a89d10eae81026508f7b9602c31cc52af8bfe13de71cdf7a1042b) → sweep [tx `0x81df2c58…`](https://etherscan.io/tx/0x81df2c582e943b0cdde341e3d42f448c3b2e6e3b5e69bd07ecd3367921a43348) |
| **Total** | 5 addresses | **100,497,450** | **≈ $43.7M** | | 1 of 5 | |

- The 21 Sep send ([tx `0x13df98ebcd46…`](https://etherscan.io/tx/0x13df98ebcd46cb359d06022a5ae2631780a5e532e36fef7dd35c8546d3fb13f7)) was swept to Coinbase 10 four minutes later ([tx `0xcb2612aa97f6…`](https://etherscan.io/tx/0xcb2612aa97f6b20693de46c4df4220468a0f0c8328bbf13858d69b616741dd9f)). 21 Sep and 22 Sep were both pump days on Gate closes (+31.7% / +18.5%), so the call does not depend on how the day boundary is drawn.
- `0x5240…` also sent **8,316,583 ONDO to [`0x90b1dd36…2486`](https://etherscan.io/address/0x90b1dd36e7379b85a16a898b35d8fe77a9e02486) on 10 Apr 2026** ([tx `0x5541807c…`](https://etherscan.io/tx/0x5541807cc730c536b47535cfd6edb8c5596d538b79909685c78a00e45f953747); not a pump day, −0.3%). Arkham labels that address "Coinbase Prime Custody" ([Arkham](https://intel.arkm.com/explorer/address/0x90b1dd36e7379b85a16a898b35d8fe77a9e02486)). It moved the same amount on to [`0x1d1daecc…`](https://etherscan.io/address/0x1d1daeccc6a2eeb5044b5ef25a3837591211bac0) on 16 Jul 2026 ([tx `0x12f827c1…`](https://etherscan.io/tx/0x12f827c16fe3564097d0bde007631d39e3528437a9c00dee1945dfe95bbc5b61)), a pump day (+11.4%); that receiver is not identified.
- **Labels:** the Coinbase link rests on two independent Tier B sources, Arkham's "Coinbase Deposit" labels on the five receivers ([Tier B] Arkham, read 15 Nov 2026 ~11:00 AM MST (signed-in account)) and Etherscan's public "Coinbase 10" tag on the address they all swept into, plus the [Tier A] sweep pattern. Treated as verified. The "Coinbase Prime Custody" label on `0x90b1…` is Arkham only, so [Unverified].
- **Who sent it:** `0xEA57…` is funded only by Ondo's admin Safe, and the same test-payer `0xd6471797…` precedes every one of its payouts. That looks like a scheduled payout to many parties (investors, staff, partners). The five Coinbase addresses could belong to payees, not to Ondo itself. Ondo publishes no recipient list, so this can't be told apart.
- Exchange deposits are credited to one account. Whether that ONDO was sold happens inside Coinbase and is not visible on-chain.
- Real Rails treasury badge: **Under Investigation** (CAUTION until 9 Dec 2026; see the 9 Dec "Under Investigation opened" appendix).

**What it means:** Tokens released from Ondo's admin Safe reached Coinbase directly: 100.5M ONDO (~$44M) in seven weeks, including 18.2M on a +31.7% pump day. Nothing was disclosed. One of five exchange sends on a pump day is in line with chance, and the coins may have gone to payees, not to Ondo, so this is not on-chain proof that Ondo itself dumped. Under the 16 Nov 2026 one-hop amendment, a one-hop transfer is still a **proven sale** when the project published no plausible reason covering these specific sends (condition (c)). That is the case here.

- **One-hop check (17 Nov 2026, Madman's Option 3):** Official sources were searched for a published reason covering the `0xEA57…` → Coinbase payouts (funding from 22 Apr 2026; Coinbase deposits 27 Aug – 13 Oct 2026), including market-making, payroll, grants, custody, OTC, a vesting/unlock schedule, treasury ops, or ecosystem programs. [FIP-08](https://forum.fluxfinance.com/t/fip-08-release-of-the-ondo-token-lock-up/563) and the [Foundation docs](https://docs.ondo.foundation/ondo-token) only set anniversary unlocks 12/24/36/48/60 months after the 18 Jan 2024 public launch — January cliffs, not this April–October window. The 18 Jun 2026 MiCA white paper repeats that schedule and states the 12- and 24-month tranches had already unlocked. The [Foundation wallet disclosure](https://blog.ondo.foundation/ondo-foundation-group-wallet-address-disclosure/) (last updated 26 Aug 2026) lists locked tokens in admin Safe `0x677F…` only; it does not mention `0xEA57…`, Coinbase, or any payout program. Ondo's blog, [@Ondo](https://x.com/Ondo) and [@OndoFoundation](https://x.com/OndoFoundation) posts, and the Ondo DAO [Tally](https://www.tally.xyz/gov/ondo-dao/proposals) list (no proposal after FIP-08 in Jan 2024) contain no covering disclosure. A later community [treasury-transparency roadmap](https://forum.fluxfinance.com/t/proposal-ondo-dao-activation-roadmap-treasury-transparency-sustainability-fund-and-market-operations-framework/1032) is not an official post and does not cover these sends. (a) No: no Coinbase account is attributed to the team. (b) No: no on-chain sale is shown. (c) Yes: no plausible published reason covers these specific sends, so the one-hop transfer is a **proven sale**. Disclosure quality is `silence`. The silence penalty applies: Selling is capped at 3 and cannot be scored higher.
- **Correction, 17 Nov 2026:** `one_hop_sale_status` **not_proven → proven**. Selling **4 → 3**. Overall **4.7 → 4.6**. Still FAIL. Selling now also trips the hard gate. `pump_day_undisclosed_penalty_applied`: true.
- **Penalty check (16 Nov 2026 rules):** applied. **Disclosure quality:** silence. Pump days from Gate ONDO_USDT UTC daily closes, re-run 17 Nov 2026 with scripts/pump_day_test.py (51 of 361 days).

## 📊 Tokenomics & supply · 2/10 · ❌ FAIL

| Item | Value | Source |
|---|---|---|
| Max supply (docs / MiCA) | 10B, "no scheduled or planned inflation". **Note:** Admin Safe 5,179,207,574 plus CoinGecko circulating 4.87B is about 10.05B, above the 10B cap, so the two figures need reconciling | [Tier A] docs; circulating [Tier B] CoinGecko |
| Mint function | **Live.** Any `MINTER_ROLE` holder can mint, capped only by uint96 | [Tier A] verified source |
| FIP-08 | Anniversary unlocks each January 2025–2029 | [Tier A] [FIP-08](https://forum.fluxfinance.com/t/fip-08-release-of-the-ondo-token-lock-up/563) |
| Jan 2027 tranche | Real Rails: 1.94B (19.4%) on 18 Jan 2027 · trackers: ~1.71B | [Unverified] — governance promise, not an on-chain vest |
| Observed releases | ~100–150M ONDO a month leaking into supply recently | Research model from chain flows |
| Burns | None claimed | [Tier A] |

**What it means:** The code allows unlimited minting and the "unlock schedule" is a promise, not a lock. The Admin Safe balance plus CoinGecko circulating already sums to more than the 10B cap, which is an open item.

## 💧 Liquidity & market · 9/10 · ✅ PASS

- $95.8M 24h volume on a $1.52B cap; listed on all major venues.

## 🧑‍💻 Product & development · 7/10 · ✅ PASS

- Live: USDY, OUSG, Ondo Global Markets (tokenized stocks), Flux.
- **Abandoned:** Ondo Chain L1 — never reached mainnet, discontinued 27 Jul 2026, replaced by off-chain "Ondo Network."
- GitHub `ondoprotocol`: 16 repos, 4 pushed in 90 days, last push 27 Oct 2026.

## 🤝 Adoption & customers · 7/10 · ✅ PASS

| Claim | Status |
|---|---|
| Mastercard MTN's first RWA provider; OUSG backed mainly by BlackRock BUIDL + Franklin + WisdomTree | Confirmed |
| Acquired Oasis Pro (BD, ATS, TA) | Confirmed |
| SEC investigation closed without charges | Confirmed |
| DTCC Industry Working Group participant | Confirmed |
| "Partnered with BlackRock" | Partly |
| "BlackRock, Fidelity, JPMorgan, Goldman are inside Ondo" | False |

## 🛡️ Security & audits · 6/10 · ✅ PASS

- No ONDO hack on file. Token has no pause or blacklist and is not upgradeable. USDY/OUSG admin and KYC controls not fully reviewed [Unverified].

## ⚖️ Regulatory · 7/10 · ✅ PASS

- SEC-registered adviser, FinCEN MSB, broker-dealer/ATS via Oasis Pro; OUSG under Reg D 506(c)/3(c)(7); USDY under Reg S. SEC investigation closed without charges.

**What it means:** The company is one of the more regulated names in crypto. None of that attaches to the ONDO token.

## 📅 Catalysts & calendar · 3/10 · ❌ FAIL

| Date | Event |
|---|---|
| 18 Jan 2027 | FIP-08 anniversary unlock (1.71–1.94B, figures disputed) |
| Open | Del. Ch. 2026-0978 outcome |

## 🚩 Red lines status

| Red line | Status |
|---|---|
| Hack / exploit | 🟢 None |
| Mint role used | 🟢 Not used (supply exactly 10B on 10 Oct) — 🔴 still possible |
| Control dispute at the company | 🟡 Active litigation |
| Admin-Safe funds → exchange, undisclosed | 🔴 Yes: 100.5M ONDO into Coinbase via [`0xEA57…`](https://etherscan.io/address/0xEA5785e1727DE2Ba2CEfd102Cb2Dd91E018675e1), 27 Aug – 13 Oct 2026; 18.2M on the 21 Sep pump day ([send](https://etherscan.io/tx/0x13df98ebcd46cb359d06022a5ae2631780a5e532e36fef7dd35c8546d3fb13f7) · [sweep](https://etherscan.io/tx/0xcb2612aa97f6b20693de46c4df4220468a0f0c8328bbf13858d69b616741dd9f) · [Arkham label](https://intel.arkm.com/explorer/address/0x8119e9ffc2aca20b8a121792fe21149c1b7d1f46)) |

## 🏷️ Attribution confidence (16 Nov 2026 rules)

*Only a verified entity label with on-chain proof, or a second independent source, can move Selling or Holdings. Unlabelled or low-confidence attributions are described but do not move a score on their own. Dual review of Selling and Holdings: not run (single scorer).*

| Address | Label | Source | Confidence | Independent corroboration | Effect on score |
|---|---|---|---|---|---|
| [`0xEA57…75e1`](https://etherscan.io/address/0xEA5785e1727DE2Ba2CEfd102Cb2Dd91E018675e1) | Safe funded only by Ondo's admin Safe | Etherscan funding (on-chain) | high | yes (on-chain) | Selling: 100.5M ONDO into five Coinbase deposit addresses, 18.2M on the 21 Sep 2026 pump day |

## 📚 Sources

- [Tier A] Methodology update 16 Nov 2026: no new Arkham lookups; the attribution table uses evidence already cited in this report.
- [Tier A] Ethereum verified source, RPC and Blockscout holder/log reads, 10 Oct 2026
- [Tier A] [docs.ondo.foundation/ondo-token](https://docs.ondo.foundation/ondo-token) · [FIP-08](https://forum.fluxfinance.com/t/fip-08-release-of-the-ondo-token-lock-up/563)
- [Tier A] One-hop check, 17 Nov 2026: [FIP-08](https://forum.fluxfinance.com/t/fip-08-release-of-the-ondo-token-lock-up/563); [Foundation docs](https://docs.ondo.foundation/ondo-token); [Foundation wallet disclosure](https://blog.ondo.foundation/ondo-foundation-group-wallet-address-disclosure/) (updated 26 Aug 2026); [Ondo DAO proposals on Tally](https://www.tally.xyz/gov/ondo-dao/proposals) (none after FIP-08); Ondo blog index; official X accounts [@Ondo](https://x.com/Ondo) and [@OndoFoundation](https://x.com/OndoFoundation). No published reason covering the `0xEA57…` → Coinbase payouts was found.
- [Tier A] [Delaware CourtConnect 2026-0978](https://courtconnect.courts.delaware.gov/cc/cconnect/ck_public_qry_doct.cp_dktrpt_docket_report?case_id=2026-0978)
- [Tier A] [SEC EDGAR CIK 1949480](https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=1949480)
- [Tier A] DefiLlama fees/revenue, 13 Nov 2026 · ondo.finance product figures, 3 Nov 2026
- [Tier A] CoinGecko `ondo-finance`, 14 Nov 2026 9:08 AM MST
- [Tier A] Etherscan v2 API `tokentx` / `tokenbalance` for `0x677F…`, `0xEA57…`, `0x5240…`, the five Coinbase deposit addresses and `0x90b1dd36…`; read 15 Nov 2026 ~11:15 AM MST · CoinGecko `ondo-finance` 365-day daily closes, 15 Nov 2026
- [Tier B] The Block and CoinDesk coverage of Ondo's 25 May 2026 announcement that Nathan Allman had died and Ian De Bode was CEO (issuer LinkedIn / X post not re-opened this pass); CoinDesk 23 Sep 2026 · Nansen pack 9 Nov 2026
- [Tier B] Arkham, read 15 Nov 2026 ~11:00 AM MST (signed-in account): "Ondo Finance" entity; labels for `0x677F…` (Ondo Finance Safe), the five "Coinbase Deposit" addresses and "Coinbase Prime Custody" `0x90b1…`. Arkham shows relative ages only; dates above come from on-chain reads where amounts match. Arkham's all-time exchange totals are Enterprise-locked, and the browser read only the first page of transfers
- [Tier B] Etherscan public name tag "Coinbase 10" for [`0xA9D1e08C7793af67e9d92fe308d5697FB81d3E43`](https://etherscan.io/address/0xA9D1e08C7793af67e9d92fe308d5697FB81d3E43)
- [Tier A] Explorer pages used (Etherscan): admin Safe [`0x677F…`](https://etherscan.io/address/0x677FD4Ed8aE623f2f625DEB2D64F2070E46cA1A1) · [`0xEA57…`](https://etherscan.io/address/0xEA5785e1727DE2Ba2CEfd102Cb2Dd91E018675e1) · [`0x5240…`](https://etherscan.io/address/0x524083970c7a1e62fbaa61d38781f87a4f191fd0) · test-payer [`0xd647…`](https://etherscan.io/address/0xd64717976a3416e5add4c9740a96b90763b8b176) · deposit addresses [`0x9532fc…`](https://etherscan.io/address/0x9532fc43f31a21b709f61c10413d875703da91d0) · [`0x48576f…`](https://etherscan.io/address/0x48576f7bccebf15381a4a11a42b277bbb8b4e7ff) · [`0x8119e9…`](https://etherscan.io/address/0x8119e9ffc2aca20b8a121792fe21149c1b7d1f46) · [`0xfca06e…`](https://etherscan.io/address/0xfca06e6de9e8259342cff142e1e3821da8ed6175) · [`0x2b47bc…`](https://etherscan.io/address/0x2b47bca4fa2e744231727ad9b8245f285ab760f9) · [`0x90b1…`](https://etherscan.io/address/0x90b1dd36e7379b85a16a898b35d8fe77a9e02486) · [`0x1d1d…`](https://etherscan.io/address/0x1d1daeccc6a2eeb5044b5ef25a3837591211bac0)
- [Tier B] Arkham address pages used: [0x677F…](https://intel.arkm.com/explorer/address/0x677FD4Ed8aE623f2f625DEB2D64F2070E46cA1A1) · [0xEA57…](https://intel.arkm.com/explorer/address/0xEA5785e1727DE2Ba2CEfd102Cb2Dd91E018675e1) · [0x5240…](https://intel.arkm.com/explorer/address/0x524083970c7a1e62fbaa61d38781f87a4f191fd0) · [0x9532fc…](https://intel.arkm.com/explorer/address/0x9532fc43f31a21b709f61c10413d875703da91d0) · [0x48576f…](https://intel.arkm.com/explorer/address/0x48576f7bccebf15381a4a11a42b277bbb8b4e7ff) · [0x8119e9…](https://intel.arkm.com/explorer/address/0x8119e9ffc2aca20b8a121792fe21149c1b7d1f46) · [0xfca06e…](https://intel.arkm.com/explorer/address/0xfca06e6de9e8259342cff142e1e3821da8ed6175) · [0x2b47bc…](https://intel.arkm.com/explorer/address/0x2b47bca4fa2e744231727ad9b8245f285ab760f9) · [0x90b1…](https://intel.arkm.com/explorer/address/0x90b1dd36e7379b85a16a898b35d8fe77a9e02486) · [Coinbase 10](https://intel.arkm.com/explorer/address/0xA9D1e08C7793af67e9d92fe308d5697FB81d3E43)
- [Unverified] Jan 2027 tranche size; company revenue; Foundation filings; owners of the `0xEA57…` / `0x5240…` recipient Safes and of the five Coinbase accounts; "Coinbase Prime Custody" label on `0x90b1…` (Arkham only)

## 🔗 Evidence trail

*Every link below opens the primary record (block explorer) or the label source (Arkham) for the claim. Click through to check any number yourself.*

| Claim | Evidence link(s) | Tier | Date read |
|---|---|---|---|
| **Red line:** 100.5M ONDO (≈ $43.7M) from Ondo's admin Safe, through middle Safe `0xEA57…`, into five Coinbase deposit addresses, 27 Aug – 13 Oct 2026 | Middle Safe [Etherscan](https://etherscan.io/address/0xEA5785e1727DE2Ba2CEfd102Cb2Dd91E018675e1) · [Arkham](https://intel.arkm.com/explorer/address/0xEA5785e1727DE2Ba2CEfd102Cb2Dd91E018675e1); sends: [27 Aug](https://etherscan.io/tx/0xbb656309edb5acdfe0e5694b20b3cf4b04cb50252d9df9dae81479ce9b1fc6ca) · [9 Sep](https://etherscan.io/tx/0x1a1d988d01373fa49d9dd843e7f53cf0205255538011417387b1ee95d4a74818) · [21 Sep](https://etherscan.io/tx/0x13df98ebcd46cb359d06022a5ae2631780a5e532e36fef7dd35c8546d3fb13f7) · [30 Sep](https://etherscan.io/tx/0xfd53e492a7e5e2f9b67ee25ce9c3dbed4597c2b83815e90b1dc2d181d4b57831) · [13 Oct](https://etherscan.io/tx/0xcc47888e5f6a89d10eae81026508f7b9602c31cc52af8bfe13de71cdf7a1042b) | A (chain) + 2× B labels | 15 Nov 2026 ~11:15 AM MST |
| **Pump-day send:** 18,196,018 ONDO on 21 Sep 2026 14:03 UTC (+31.7% 5-day, Gate) into Coinbase deposit `0x8119…1f46`, swept 4 min later | [send tx](https://etherscan.io/tx/0x13df98ebcd46cb359d06022a5ae2631780a5e532e36fef7dd35c8546d3fb13f7) · [sweep tx](https://etherscan.io/tx/0xcb2612aa97f6b20693de46c4df4220468a0f0c8328bbf13858d69b616741dd9f) · [deposit on Etherscan](https://etherscan.io/address/0x8119e9ffc2aca20b8a121792fe21149c1b7d1f46) · [Arkham “Coinbase Deposit”](https://intel.arkm.com/explorer/address/0x8119e9ffc2aca20b8a121792fe21149c1b7d1f46) | A + B | 15 Nov 2026 |
| The five receivers are Coinbase deposit addresses (all swept to Coinbase 10 within 3–5 min) | Sweeps: [27 Aug](https://etherscan.io/tx/0xa4a0211e989888dd183dca5c73b891b0b328d876c7fc4321cd203c84f716237f) · [9 Sep](https://etherscan.io/tx/0xfe18e59112479e1b21936c51cc16464979f2b24f20e83451a83ba9839ddada4c) · [21 Sep](https://etherscan.io/tx/0xcb2612aa97f6b20693de46c4df4220468a0f0c8328bbf13858d69b616741dd9f) · [30 Sep](https://etherscan.io/tx/0xbfe030e3f9c01bcf68ba5e5ea85cda7f0462a7e569efe2a35676e91959e14b31) · [13 Oct](https://etherscan.io/tx/0x81df2c582e943b0cdde341e3d42f448c3b2e6e3b5e69bd07ecd3367921a43348) · Coinbase 10 [Etherscan tag](https://etherscan.io/address/0xA9D1e08C7793af67e9d92fe308d5697FB81d3E43) · Arkham labels: [0x9532](https://intel.arkm.com/explorer/address/0x9532fc43f31a21b709f61c10413d875703da91d0) · [0x4857](https://intel.arkm.com/explorer/address/0x48576f7bccebf15381a4a11a42b277bbb8b4e7ff) · [0x8119](https://intel.arkm.com/explorer/address/0x8119e9ffc2aca20b8a121792fe21149c1b7d1f46) · [0xfca0](https://intel.arkm.com/explorer/address/0xfca06e6de9e8259342cff142e1e3821da8ed6175) · [0x2b47](https://intel.arkm.com/explorer/address/0x2b47bca4fa2e744231727ad9b8245f285ab760f9) | A pattern + 2× B | 15 Nov 2026 |
| `0xEA57…` is funded only by the admin Safe: 725M ONDO in five lots (22 Apr – 23 Sep 2026) | [22 Apr 125M](https://etherscan.io/tx/0x95b3e7409ba22bbac9e7157114ab83a8491d70a25dcaaecd2e9cd876784d9070) · [11 May 150M](https://etherscan.io/tx/0xe53c865f6e9fe67c1ece9a5edbd72696541e7011955c5f1ff6281ae3c01229c5) · [22 Jun 150M](https://etherscan.io/tx/0x33cca98b95a4141495fc7ae7d483e2472b7699e27ee528e265f22505e113d19b) · [21 Aug 150M](https://etherscan.io/tx/0xf84d62650ccacd6e4e98841fe86c1f961d984957873dc07f96610c206f8ae3d8) · [23 Sep 150M](https://etherscan.io/tx/0xaf248808b0611bc75d73db9d36f9c48be12144610aee61026471a7d732491256) | A | 15 Nov 2026 |
| Admin Safe `0x677F…A1A1` holds 5,179,207,574 ONDO (51.8%) and has MINTER / ADMIN roles; Arkham: "Ondo Finance: Gnosis Safe Proxy" | [Etherscan](https://etherscan.io/address/0x677FD4Ed8aE623f2f625DEB2D64F2070E46cA1A1) · [Arkham](https://intel.arkm.com/explorer/address/0x677FD4Ed8aE623f2f625DEB2D64F2070E46cA1A1) · token [contract](https://etherscan.io/address/0xfAbA6f8e4a5E8Ab82F62fe7C39859FA577269BE3) | A + B | 15 Nov 2026 |
| Same test-payer `0xd647…b176` precedes every `0xEA57…` payout (scheduled-payout pattern) | [Etherscan](https://etherscan.io/address/0xd64717976a3416e5add4c9740a96b90763b8b176) | A | 15 Nov 2026 |
| `0x5240…` → "Coinbase Prime Custody" `0x90b1…` 8.32M ONDO (10 Apr 2026), then on to `0x1d1d…` on a 16 Jul pump day | [10 Apr send](https://etherscan.io/tx/0x5541807cc730c536b47535cfd6edb8c5596d538b79909685c78a00e45f953747) · [16 Jul onward](https://etherscan.io/tx/0x12f827c16fe3564097d0bde007631d39e3528437a9c00dee1945dfe95bbc5b61) · [Arkham label (one source)](https://intel.arkm.com/explorer/address/0x90b1dd36e7379b85a16a898b35d8fe77a9e02486) | A + one B → label [Unverified] | 15 Nov 2026 |
| `0x5240…` received 1.548B ONDO from the admin Safe (2025 – Jan 2026) | [Etherscan](https://etherscan.io/address/0x524083970c7a1e62fbaa61d38781f87a4f191fd0) · [Arkham](https://intel.arkm.com/explorer/address/0x524083970c7a1e62fbaa61d38781f87a4f191fd0) | A | 15 Nov 2026 |

---

## 🔎 Open items and how to close them

| # | Open item | Exactly how to close it | Cost / access |
|---|---|---|---|
| 1 | **Whose Coinbase accounts got the 100.5M ONDO** (`0xEA57…` → 5 deposit addresses, incl. 18.2M on 21 Sep) | Ask Ondo for the `0xEA57…` payout list (investor / contributor / partner unlocks) and whether any Ondo entity holds a Coinbase account; look for a matching Coinbase Prime / Coinbase custody disclosure | Free (request) |
| 2 | **Owners of the ~30 Safes paid by `0xEA57…` and `0x5240…`** (11 of 33 `0xEA57…` sends were on pump days, ~6 expected) | Read each Safe's `getOwners()` and match signers across Safes and to `0xd6471797…` (the wallet that test-pays every recipient); Arkham / Nansen labels for each Safe; trace their onward sends to exchanges | Free (RPC) · Nansen paid |
| 3 | **Second label for `0x90b1…` (Arkham: Coinbase Prime Custody)** | Nansen or Etherscan label for the address | Nansen paid / free |
| 4 | **Where `0x1d1daecc…` took the 8.32M on 16 Jul (pump day)** | Etherscan `tokentx` for `0x1d1daecc…` and its next hop | Free |
| 5 | **Jan 2027 tranche size (1.71B vs 1.94B)** | Ondo Foundation governance post or a signed FIP-08 schedule | Free |
| 6 | **Who signs the 4-of-7 admin Safe** | Safe `getOwners()` plus Ondo disclosure; Arkham signer tags | Free |
| 7 | ~~FIP-08 timing vs the `0xEA57…` payout window~~ **Done 17 Nov 2026:** FIP-08 is a January anniversary schedule and does not cover the Apr–Oct 2026 Coinbase payouts. No other official reason was found, so `one_hop_sale_status` is **proven** and Selling is **3** after the silence penalty. **Reversed 9 Dec 2026 (9:46 AM MST, Madman):** `one_hop_sale_status` is now **not proven** and Selling is **4** (see the "Sale not proven, coins went to custody" appendix) | — | — |
| 8 | **Admin Safe 5,179,207,574 + CoinGecko circulating 4.87B ≈ 10.05B, above the 10B cap** | Reconcile CoinGecko circulating with the Safe balance and any already-circulating unlocks | Free |
| 9 | **Re-count the 11-of-33 `0xEA57…` pump-day sends against Gate pump days** (those counts may still use the earlier day set) | Re-run the send list against the 17 Nov 2026 Gate pump-day list | Free |

---

### How scores work

- Each section is scored **0–10** from the evidence on the page. **6 or more = ✅ PASS.** Under 6 = ❌ FAIL. "Not proven" counts as a fail.
- **Overall** = weighted average: Revenue ×3, Selling behavior ×2, Holdings ×1.5, Liquidity ×1.5, every other section ×1. Overall PASS needs **6.0 or more**.
- **Hard gates:** if Revenue or Selling behavior scores **3 or below**, the overall verdict is ❌ FAIL regardless of the average.
- **Pump day** = a daily close at least 10% above the close five days earlier. A team, foundation or treasury wallet selling (or funding a wallet that sells) on a pump day, without disclosure, fails Selling behavior.
- Sources: [Tier A] = primary (chain reads, official docs, filings, the DEX's own API). A fact needs 1 Tier A or 2 Tier B, or it is marked [Unverified]. Unknowns say "Not found" and what would answer them.
- Research only. Not investment advice.

---

## Research update 24 Nov 2026 (MST): rails-vs-tokens context — reported only, unscored

A 24 Nov 2026 desk review of payments and TradFi rails (Tempo’s official no-native-token fee design, the HSBC–Uber Canton treasury pilot, and Zebec Super App volume claims) compared how value accrues when a project has a public token and when it does not. This ONDO report is unchanged: the products generate fees and the token has no cash-flow claim (see Revenue; `revenue_reaches_holders` remains no). The comparison table is in the ZBCN and CC 24 Nov 2026 research updates. No score, badge, formula, or holder-accrual change.

## Nansen-month findings, 24 Nov 2026 (MST) — reported only, unscored

This appendix publishes findings from the desk's 24 Nov 2026 holder and treasury research. It does not change the v3 score, badge, gates, formula or `revenue_reaches_holders`. Labels marked **Nansen-labeled** come from one third-party labeler and are treated as leads. Under process rule P12, every Nansen balance or holder figure used here was checked against a direct on-chain read before use, and mismatches were discarded. Hypotheses are labelled **Unverified**. Times are MST.

### Tracking update: the #2 ONDO holder is an exchange wallet
- [`0x460a…6537`](https://etherscan.io/address/0x460ae5a6666fcb9635ba99b541b31279e5966537) holds 723.87M ONDO (7.24%), making it the second-largest holder after the **Nansen-labeled** "Ondo Finance: Treasury" [`0x677f…a1a1`](https://etherscan.io/address/0x677fd4ed8ae623f2f625deb2d64f2070e46ca1a1) (5.18B, 51.8%). It is an **Upbit exchange wallet**, not an insider or team wallet:
  - It is **Nansen-labeled** "Upbit: Hot Wallet". It was first funded by the **Nansen-labeled** "Upbit: Main Wallet" [`0x7013…8094`](https://etherscan.io/address/0x7013841424b78d17848c31d64c02fa26b01b8094) on 3 Jun 2024, 7:02 AM MST ([tx `0x7163a04b…`](https://etherscan.io/tx/0x7163a04b0eaa84b38c20d08e7b692eb69e8eb8f48863c70b4963fe64b1ff2f8d), 0.01776 ETH, confirmed on-chain).
  - From May to Nov 2026, almost all its counterparties were five Nansen-labeled "Upbit: Main Wallet" addresses: about $190M in and $168M out. These are **Nansen USD estimates**, not on-chain figures.
  - Etherscan separately labels it "Upbit: Cold Wallet 2" (page read 24 Nov 2026, 4:00 AM MST).
- So ONDO's concentration figures should treat this 7.24% as exchange custody belonging to Upbit's customers. The wallet was removed from the desk's unlock-distribution watch; the Ondo Finance treasury wallet stays on it.
- **P12 recheck (on-chain, 24 Nov 2026):**
  - `balanceOf` read 723,893,791 ONDO (7.24%) at 5:40 AM MST. The extra +0.02M is new inflow since the 4:00 AM read, not a mismatch.
  - The treasury share read 51.79%.
  - The first-funding transaction matches.
  - The USD flow figures are Nansen display values and can't be read from the chain, so they are marked as estimates.

### Holder mix (top 100 holders)
- Exchange share of the top 100 holders: **27.00%** of supply in Nansen-labeled exchange and DEX-pool wallets (Nansen holders pass, 24 Nov 2026).
- Issuer and other named holders: Issuer-held: Nansen-labeled "Ondo Finance: Treasury" 51.79%, plus Nansen-labeled "Flux Finance: Team Multisig" 1.00%. The #2 holder (7.24%) is an Upbit exchange wallet (see the 24 Nov tracking update).
- Checked on-chain: `balanceOf` / `totalSupply` read on each wallet named above (public Ethereum RPC), 24 Nov 2026, about 4:35 AM MST; every figure matched. The exchange share itself is Nansen's top-100 sum and was checked on-chain only through its largest wallets.
- Unscored: this line has no effect on the score, badge or ranking. Labels are Nansen's (a third-party labeler) and are leads, not confirmed ownership.

## Treasury follow-up, 9 Dec 2026 (MST): the Safe's Coinbase sends started in April — reported only, unscored

This appendix does not change the v3 score, badge, gates, formula or `revenue_reaches_holders`. Transfers were read from the full Blockscout ONDO history of Safe [`0xEA57…75e1`](https://etherscan.io/address/0xEA5785e1727DE2Ba2CEfd102Cb2Dd91E018675e1) and spot-checked with transaction receipts. Pump days were re-run with `scripts/pump_day_test.py` on Gate ONDO_USDT UTC closes (49 of 360 days). Times are UTC dates.

- The red line above counted 100.5M ONDO into five Coinbase deposit addresses from 27 Aug to 13 Oct 2026. The full history shows **seven earlier sends of the same kind, 139.5M ONDO from 23 Apr to 18 Aug 2026**. In total, **12 sends and 240.0M ONDO** went to Coinbase deposit addresses that forwarded the same day to Coinbase.
- **5 of the 12 fell on pump days:** 4 May (+19.3%, [send](https://etherscan.io/tx/0xd8c1d8445c67a26d086ab4f872d056b451ea9c26e4cea9ba6dff96fb7c2258a0)), 12 May (+10.2%, [send](https://etherscan.io/tx/0x674f60e1d0ea64bf396fe36eac8e7d83b66e43f3878687dca83cde6971b46595)), 21 May (+20.3%, [send](https://etherscan.io/tx/0xa4981b34dab1a30f8b3189d3188153f22cc5167e08a11a267490aa851b20ede3)), 17 Jul (+15.6%, [send](https://etherscan.io/tx/0x1a7b2a9d72a40624d668dd37b30d35ca2d1663a823c037b60285e475c39679c4)) and 21 Sep (+31.7%, already listed). Pump days are 13.6% of the year, so 5 of 12 is unlikely by chance (one-sided binomial p ≈ 0.016). At the 20% threshold there are 2 hits (p ≈ 0.10).
- The other sends: 23 Apr 15.04M ([send](https://etherscan.io/tx/0x5d689f93586164fe2c3323df9f089fdf9bce864ad2c5eb7cf431e7b4a8453bdd)), 12 Jun 23.98M ([send](https://etherscan.io/tx/0x7896ff6ee5b666a0f2944d10fe0075f43c802b9618721190925abc5324897ce7)), 18 Aug 9.43M ([send](https://etherscan.io/tx/0x36aa0b643b1eef28c9be839bf1291c337e720604f84e8d0c534515bf55dd1220)).
- On several of these days, Coinbase moved similar amounts on into Coinbase Prime custody wallets (Nansen-labeled). So custody is not ruled out, and no sale is proven. The Safe's other sends (about 449M) went to Safes that split them into ~4M lots for many unlabeled addresses; purpose **Unverified**.

## Under Investigation opened, 9 Dec 2026 (MST): where the Safe's 240M ONDO went after Coinbase — reported only, unscored

Madman approved opening a formal review on 9 Dec 2026 (6:29 AM MST). The Real Rails treasury badge moves from CAUTION to **Under Investigation**. This appendix does not change the v3 score, verdict, gates, red-line fields, formula or `revenue_reaches_holders`. Transfers were read from ONDO `Transfer` logs in Ethereum receipts (public RPC, 9 Dec 2026, about 6:40 AM MST); destination labels are Nansen's unless stated, and are leads.

- **The 12 sends:** Safe [`0xEA57…75e1`](https://etherscan.io/address/0xEA5785e1727DE2Ba2CEfd102Cb2Dd91E018675e1) sent 240.0M ONDO to 12 single-use Coinbase deposit addresses (23 Apr – 13 Oct 2026). Each was swept to Coinbase 10 [`0xa9d1…3e43`](https://etherscan.io/address/0xa9d1e08c7793af67e9d92fe308d5697fb81d3e43) within 3–7 minutes.
- **New: what Coinbase did next.** Within 1–7 minutes of each sweep, Coinbase 10 sent almost the same amount out in **one batch transaction** to Coinbase Prime custody wallets and to wallets Nansen labels "ONDO Custody Vaults" and "ONDO Investment Recipient". Across the 12 batches that is **236.9M of 240.0M (98.7%)**.

| Day (2026) | Sent | 5-day change (Gate) | Safe → Coinbase deposit | Coinbase batch out | Batch total | Price 24h later |
|---|---|---|---|---|---|---|
| 23 Apr | 15.04M | +1.6% | [`0x5d689f93…`](https://etherscan.io/tx/0x5d689f93586164fe2c3323df9f089fdf9bce864ad2c5eb7cf431e7b4a8453bdd) | [`0xa287be5c…`](https://etherscan.io/tx/0xa287be5ca412c2c263d99aeb8136c82e3aabdce35e3350c10c5a3ff5b07c7d4b) | 14.01M to 3 wallets | +1.0% |
| 4 May | 22.48M | +19.3% (pump) | [`0xd8c1d844…`](https://etherscan.io/tx/0xd8c1d8445c67a26d086ab4f872d056b451ea9c26e4cea9ba6dff96fb7c2258a0) | [`0xf725ff64…`](https://etherscan.io/tx/0xf725ff64d170faa97782fa9dab4e6a0210574d4fb8573126fa41a037a8b5433c) | 22.51M to 6 wallets | +2.9% |
| 12 May | 18.84M | +10.2% (pump) | [`0x674f60e1…`](https://etherscan.io/tx/0x674f60e1d0ea64bf396fe36eac8e7d83b66e43f3878687dca83cde6971b46595) | [`0x14484c3f…`](https://etherscan.io/tx/0x14484c3f2f78b766a7c10137886770419f7a59ea15c82f87a96bcc547be93a2b) | 18.67M to 4 wallets | -7.4% |
| 21 May | 23.68M | +20.3% (pump) | [`0xa4981b34…`](https://etherscan.io/tx/0xa4981b34dab1a30f8b3189d3188153f22cc5167e08a11a267490aa851b20ede3) | [`0x7497b596…`](https://etherscan.io/tx/0x7497b59638a17ea11b637f4a102842df5ede4b32ddd60f284851501d5340da4d) | 22.88M to 7 wallets | +13.7% |
| 12 Jun | 23.98M | +1.3% | [`0x7896ff6e…`](https://etherscan.io/tx/0x7896ff6ee5b666a0f2944d10fe0075f43c802b9618721190925abc5324897ce7) | [`0x04c367cc…`](https://etherscan.io/tx/0x04c367cc49cd65b9302e1e738da24e94a83038994268066defc2722004aaf8dd) | 23.93M to 6 wallets | -0.4% |
| 17 Jul | 26.06M | +15.6% (pump) | [`0x1a7b2a9d…`](https://etherscan.io/tx/0x1a7b2a9d72a40624d668dd37b30d35ca2d1663a823c037b60285e475c39679c4) | [`0x104e3356…`](https://etherscan.io/tx/0x104e335695701ae09543721cda740500da51fa50e396c795d25aeb82418c8f83) | 25.60M to 11 wallets | -9.7% |
| 18 Aug | 9.43M | -2.6% | [`0x36aa0b64…`](https://etherscan.io/tx/0x36aa0b643b1eef28c9be839bf1291c337e720604f84e8d0c534515bf55dd1220) | [`0xabb0f98b…`](https://etherscan.io/tx/0xabb0f98b0813055c33cf843d15e9232c6de33770c29100dae4475c5b9d4ead37) | 9.53M to 3 wallets | +7.6% |
| 27 Aug | 22.86M | +3.7% | [`0xbb656309…`](https://etherscan.io/tx/0xbb656309edb5acdfe0e5694b20b3cf4b04cb50252d9df9dae81479ce9b1fc6ca) | [`0x459b92a1…`](https://etherscan.io/tx/0x459b92a128aaaa09d42155a9089515ebf142e26f1a6e1d85e0d1bc11d01d1a8a) | 21.98M to 6 wallets | -4.6% |
| 9 Sep | 15.05M | +0.6% | [`0x1a1d988d…`](https://etherscan.io/tx/0x1a1d988d01373fa49d9dd843e7f53cf0205255538011417387b1ee95d4a74818) | [`0x0c0754ce…`](https://etherscan.io/tx/0x0c0754ce9b8bbbcec7d34132383145e4bd63f073beab4d43df20f442a848febc) | 15.06M to 3 wallets | -7.0% |
| 21 Sep | 18.20M | +31.7% (pump) | [`0x13df98eb…`](https://etherscan.io/tx/0x13df98ebcd46cb359d06022a5ae2631780a5e532e36fef7dd35c8546d3fb13f7) | [`0xe432ea0e…`](https://etherscan.io/tx/0xe432ea0e6a356b20f80eb2522e9f965e9e79d5856c44ab152516a89a0558e412) | 18.38M to 4 wallets | -5.0% |
| 30 Sep | 23.79M | -9.0% | [`0xfd53e492…`](https://etherscan.io/tx/0xfd53e492a7e5e2f9b67ee25ce9c3dbed4597c2b83815e90b1dc2d181d4b57831) | [`0x401691a4…`](https://etherscan.io/tx/0x401691a4748918e01cc2a2b831b48fe6188a6ffc931bf5616fac97693dde6dd4) | 23.72M to 5 wallets | -1.8% |
| 13 Oct | 20.60M | -0.5% | [`0xcc47888e…`](https://etherscan.io/tx/0xcc47888e5f6a89d10eae81026508f7b9602c31cc52af8bfe13de71cdf7a1042b) | [`0xb1528c94…`](https://etherscan.io/tx/0xb1528c94fa5c420effa113a7616db679f584435f11d4c876c78b1933a481b66b) | 20.65M to 4 wallets | -5.7% |

- **Where the 236.9M sits now** (Nansen counterparties since April plus `balanceOf` today):
  - **27.7M** went to five wallets that have not sent any ONDO since April: "ONDO Custody Vaults" `0x02bf…`, `0xf3fa…`, `0xa4f6…`, "ONDO Investment Recipient" `0x05ce…`, and `0x50ca…`. Three of them hold exactly the same balance (about 57.28M each), which looks like equal allocation tranches (Unverified).
  - **58.8M** went to four Prime custody wallets that only moved ONDO on to other Prime custody wallets or to one unlabeled wallet.
  - **150.2M** went to ten Prime custody wallets that move large amounts back and forth with Coinbase 10 (in ≈ out). After that, the trail is inside Coinbase's own ledger, so a sale can be neither seen nor ruled out.
- **No proceeds came back.** No stablecoin or ETH has ever flowed back to the Safe or to "Ondo Finance: Treasury" (Nansen counterparties, Jun 2025 – Dec 2026). Nothing from these wallets went to another exchange.
- **Timing:** 5 of the 12 sends fell on pump days (p ≈ 0.016 at the 10% threshold; p ≈ 0.10 at 20% and 0.21 at 30%). In the 24 hours after each send, the price fell 8 times and rose 4 (median −3.2%). The sends came on irregular dates, in odd, computed-looking amounts (e.g. 23,684,217 ONDO), unlike the round 20–26M lots the Safe sent to other Safes.
- **Disclosure:** no Ondo statement covering these 12 sends was found. A Blockworks-compiled disclosure filing (21 Sep 2026) lists no market-making agreement or token loan, and notes that the Foundation has not disclosed its multisig set-up.
- **What it means:** the evidence now leans toward **distribution into custody accounts** (hypothesis, not a finding). Tokens fanned out to custody vaults within minutes, some still sit there untouched, and no proceeds returned. But about 150M ended up in wallets whose next step can't be seen, so a sale through Coinbase Prime is not ruled out. That is why the review is open and not closed. It would clear with an Ondo statement or document tying these sends to allocation payouts. It would become a FAIL with evidence that Ondo sold.
- **v3 field note:** when this appendix was written, `one_hop_sale_status` was **proven**. The 16 Nov amendment's condition (c) still holds (no published reason covers these sends). Madman decided on 9 Dec 2026 (9:42 AM MST) that the page should say a sale is not proven, because the coins went to custody. See the next appendix.

## Sale not proven, coins went to custody, 9 Dec 2026 (MST)

Madman decided on 9 Dec 2026 (9:42 AM MST): the page should say **a sale isn't proven; the coins went to custody**.

- **Plain language:** About 98.7% of the 240M ONDO that Safe `0xEA57…` sent to Coinbase (236.9M) went from Coinbase into custody wallets within minutes. A sale can't be seen or ruled out.
- **Field change:** `one_hop_sale_status` **proven → not proven**, in the front matter and in `data/reports/ONDO.json`.
- **Score follows the rule (Madman, 9 Dec 2026, 9:46 AM MST):** under the 16 Nov one-hop amendment a `not_proven` sale scores Selling **4** with no silence penalty. Selling **3 → 4**, overall **4.6 → 4.7**, and the Selling hard gate is off. The overall verdict stays ❌ FAIL because the Revenue hard gate (Revenue 3) still trips. `pump_day_disclosure_quality` **silence → not_applicable** and `pump_day_undisclosed_penalty_applied` **true → false**, as for other not-proven reports. The Real Rails badge is separate and stays Under Investigation.
