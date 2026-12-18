# Full onboarding process: every step, team and tool (SF account to AM handoff)

**DRAFT v0.1 · Internal · 16 Dec 2026**
Sources: Adnan's 11 Deal Management process docs (Steps 1–11) and this repo's onboarding
pack (`onboarding/`). Anything not stated in those sources is marked **TBC**. Nothing
here is guessed.

Contents
1. Team register (every team and person-role)
2. Tool register (every system, agent, document and channel)
3. Matrix: teams by stage
4. Matrix: tools by stage
5. End-to-end process, step by step (who · tool · output)
6. Gaps and TBC list (what UW, Compliance, Schemes, SE and IE need to fill in)

Service levels used throughout:
- **Full DM**: Tier 1 Gold, DM runs the deal end to end. (Some docs say Tier 1/Tier 2:
  **TBC**.)
- **Ad hoc**: other tiers, DM does the pieces Commercial asks for.
- **Under USD 12.5k EMNR**: DSR support only, for NDAs, breakglass and Ironclad.

---

## 1. Team register

| # | Team / role | What they do in onboarding | Stages | How to reach | Escalation |
|---|---|---|---|---|---|
| T1 | **Merchant** | Signs NDA; accepts quote; completes pre-vet info, questionnaires and MAF; answers UW and scheme questions; negotiates and signs contract; integrates and tests | 2–11 | Via DM (Full DM) or Commercial | Commercial owner |
| T2 | **BDR** | Converts the lead, creates the first account for a new merchant | 1 | TBC | TBC |
| T3 | **Sales** | Owns accounts; creates New Business opps; loops DM in; fixes SF errors; offers oneNDA; builds and submits quotes; raises DSRs; confirms bespoke MSA and products; owns account for 3 months after go-live | 1–11 | Opportunity owner | Sales manager: **TBC** (10-G1) |
| T4 | **Account Management (AM)** | Cross-sell for managed accounts; raises Payouts case for existing merchants; owns the merchant after handoff (MCRs, periodic reviews); upsell / downsell / churn (out of scope) | 1, 4, 9, 11 | TBC | TBC |
| T5 | **Commercial Director** | Risk-accepts NDA red flags | 2 | TBC | — |
| T6 | **Partnerships / Partner Manager** | Tags the partner on partner-sourced or influenced opps | 1 | TBC | TBC |
| T7 | **Deal Management (regional teams)** | Runs the deal: intake checks, NDA, breakglass, pre-vet support, questionnaires, MAF, UW liaison, contracts, config support, payouts completeness, chasing, go-live checks | 1–11 | DSR / Slack / email | DM leadership: **TBC** (10-G2) |
| T8 | **MENA Deal Management** | As T7, plus MENAP gateway-only MID applications; receives MIDs in MENA DM mailbox | 1, 8 | MENA DM mailbox | TBC |
| T9 | **DM leadership** | Escalation point; aligns with other teams' leadership | 10 | **TBC** (10-G2) | — |
| T10 | **Salesforce support** | Fixes CKO Merchant Name / Alias errors | 1 | salesforce.support@ mailbox | TBC |
| T11 | **Pricing team** | Approves Tier 1 Gold quotes; switches off breakglass flag for cosmetic changes | 3 | Slack | **TBC** |
| T12 | **Margin approvers** | Approve non-Tier 1 Gold quotes | 3 | Slack | **TBC** |
| T13 | **Strategic Pricing** | Bespoke pricing structures; approves and pushes a new quote when a MAF is re-raised | 3, 5 | Slack | **TBC** (10-G1) |
| T14 | **Pricing Product** | Bespoke pricing structures and product feasibility | 3 | TBC | TBC |
| T15 | **Billing (manual billing)** | Bespoke billing, e.g. separate MMB per legal entity (needs named approvers' sign-off, per Step 3 doc) | 3 | TBC | TBC |
| T16 | **Legal** | Owns NDA playbook and Gemini Gem approval; what wording can go on a quote; reviews CSA redlines in Ironclad; legal-to-legal calls | 2, 3, 6, 7 | Ironclad / TBC | **TBC** |
| T17 | **Legal Operations** | Ironclad limits (CC / reviewers) raised to them | 7 | TBC | TBC |
| T18 | **Checkout signatory** | Signs NDA and contract for the right Checkout entity (per delegated authority) | 2, 7 | Delegated authority page | — |
| T19 | **Underwriting: regional pre-vet queue** | Reviews pre-vets; records positive / neutral / negative outcome; approves exceptions and AML waivers | 4 | SF DSR queue | Pre-vet Confluence page contacts |
| T20 | **Underwriting: assigned underwriter / UW analyst** | MAF review, KYB/KYC, asks, policy exceptions, reserves, approval conditions, decision; passes payouts questionnaires to Payouts; applies for MLRO approval (new merchants) | 4, 5, 6, 7, 9 | Genesis case / email | Regional UW lead: **TBC** |
| T21 | **Regional underwriters supporting DM** | APAC: Dean Chua · EEA/UK: Jamshed Masjedi · MENA: Nassim Haddoud · Americas: **TBC** (docs conflict) | 6 | Direct | — |
| T22 | **Compliance** | Special approvals for high-risk merchants, PEPs, exceptions; periodic reviews (e.g. quarterly) | 6, 9, 11 | Via underwriter | **TBC** |
| T23 | **Commercial Compliance** | Brought in early by DM for high-risk merchants | 6 | TBC | TBC |
| T24 | **MLRO** | Approves payouts and AFT; special approvals | 4, 6, 9 | Via UW / Payouts | **TBC** |
| T25 | **Payouts team** | Reviews PTC / PTB / AFT questionnaires; MLRO application (existing merchants); scheme submission and feedback; confirms approval; passes to MC | 4, 9 | Payouts case | **TBC** (10-G1) |
| T26 | **Visa** | Scheme approval for payouts / AFT (7–14 days); scheme registrations named by MCC risk list | 4, 9 | Via Payouts | — |
| T27 | **Mastercard** | As Visa | 4, 9 | Via Payouts | — |
| T28 | **Activation** | Helps when merchant didn't receive the MAF; confirms what the dashboard MAF supports | 5 | Slack #ask-activation | TBC |
| T29 | **Merchant Configuration (MC)** | Configures entity in CAT; fixes client / entity ID errors; activates entity; sets up payouts; records MIDs and rev-share | 1, 5, 8, 9, 11 | Breakglass MCR | **TBC** (10-G1) |
| T30 | **Solutions Engineers (SE)** | Approve account config; confirm what a breakglass can configure; testing; watch first weeks live | 1, 8, 11 | TBC | **TBC** |
| T31 | **Integration Engineers (IE)** | **Not in any source doc. To be added.** | TBC | TBC | TBC |
| T32 | **Product** | Positions on product clauses in contract | 7 | Slack | TBC |
| T33 | **Marketing** | Position on the marketing clause | 7 | Slack | TBC |
| T34 | **Financial Partnership (MENAP)** | Confirms gateway route and TPA; MID application package; TPA relationship; rev-share terms | 8 | Glean agent / contact | TBC |
| T35 | **Third-Party Acquirer (TPA) / local acquirer** | Acquiring and settlement for gateway-only; holds merchant bank account; issues MID | 8 | Via Financial Partnership | — |
| T36 | **BIN sponsor (e.g. Pathward, US)** | Sponsor bank for US / sponsored regions; selected on the quote | 3, 5 | — | — |
| T37 | **Local commercial team** | Can purchase registry documents locally | 6 | TBC | — |
| T38 | **Finance** | "Finance Go Live" flag on the opportunity (owner of the rule: **TBC**) | 11 | TBC | TBC |
| T39 | **"Onboarding team"** | Receives questionnaire link (Step 4). Who this is: **TBC** | 4 | TBC | TBC |
| — | Procurement | Supplier NDAs only (out of scope) | — | — | — |

---

## 2. Tool register

### 2a. Core systems

| # | Tool | What it is / holds | Used by | Stages | Notes and gaps |
|---|---|---|---|---|---|
| S1 | **Salesforce: Accounts** | One account per legal entity; legal name, region, owner, CKO Merchant Name / Alias, secure merchant number, tier, incentive rating, currency | BDR, Sales, AM, DM | 1 | 1-G2, 1-G4 |
| S2 | **Salesforce: D&B search** | Finds / creates accounts without duplicates | BDR, Sales | 1 | — |
| S3 | **Salesforce: Opportunities** | Type (New Business / NB Cross-sell), stage path (Discover → Explore → Propose → Trade → Handover → Closed Live), close date, risk settings, Onboarding Status, Finance Go Live, guidance panel | Sales, AM, DM | 1, 3, 11 | Finance Go Live rule TBC |
| S4 | **Salesforce: DSRs** | Deal support requests: general DSR (intake), **NDA DSR**, **breakglass DSR**, **Direct Seller Pre-vet DSR**, **Platform Underwriting Pre-screen DSR** | Sales, DM, UW | 1–4 | 1-G1, 3-G7, 4-G1 |
| S5 | **Salesforce: Quote to Cash** | Quote build: payin / payout toggles, validation, MMB, client-level tiering, settlement currencies, Related Entities, Generate PDF, breakglass proof upload, statuses Draft → Accepted | Sales, DM, Pricing | 3, 8, 9 | 3-G1 to 3-G8 |
| S6 | **Salesforce: Application Form tab (MAF)** | Raises the MAF: region, opp details, Bespoke MSA, new / existing client, quote, contact, verify | DM, Sales | 5 | 5-G2, 5-G3, 5-G10 |
| S7 | **DocuSign (in Salesforce, and standalone)** | NDA signature; contract signature when Ironclad can't route it | DM, Sales | 2, 7 | — |
| S8 | **CAT (Client Admin Tool)** | Client IDs, entity IDs, configuration, pricing; DM has full access for visibility | MC, DM | 1, 5, 8, 11 | 1-G3 (no back-sync) |
| S9 | **Genesis** | UW case; approved MAF; signed contract upload; Onfido screening | UW, DM, MC | 5, 6, 7, 8 | 4-G1, 7-G3 |
| S10 | **RA tool** | UW review for dashboard-onboarded merchants | UW | 5, 6 | No Genesis shell case (7-G3) |
| S11 | **Arcstack / dashboard.checkout.com (dashboard MAF)** | MAF for US, Canada, Brazil, standalone services; UW "[Action required]" requests | Merchant, DM, UW | 5, 6 | 5-G5, 5-G6, 5-G8 |
| S12 | **Legacy MAF (shareable link)** | MAF for UK, EEA, EU | Merchant, DM | 5 | — |
| S13 | **Onfido** | ID verification: auto on MAF; integrated check in Genesis for later docs | UW | 5, 6 | — |
| S14 | **Ironclad** | CSA + accession agreement workflow (Create → Review → Sign → Archive), auto Legal triggers, repository | DM, Legal | 7 | 7-G2 |
| S15 | **Payouts case** | Case for existing merchants adding payouts / AFT. System: **TBC** | AM, DM, Payouts | 4, 9 | — |
| S16 | **Breakglass MCR** | Request to MC for manual config. System: **TBC** | DM, MC | 8 | — |
| S17 | **Gateway MID platforms: CYBS, MPGS, NPG (KSA)** | Gateway MID types for MENAP gateway-only | Financial Partnership, TPA, MC | 8 | — |

### 2b. AI agents

| # | Tool | What it does | Used by | Stages |
|---|---|---|---|---|
| A1 | **Gemini Gem: NDA reviewer** | Legal-approved; reviews NDAs against the playbook; red flags, markups, pushback email | DM | 2 |
| A2 | **Glean: PO Questionnaire Reviewer agent** | First-pass review of payouts questionnaires; gaps, blockers, draft merchant email | DM | 4, 9 |
| A3 | **Glean: Financial Partnership agent** | MENAP gateway / TPA guidance | DM | 8 |
| A4 | **Heidi's bots** | Draft chases from the Step 10 context template. Scope: **TBC** | DM | 10 |

### 2c. Policies, guides and reference data

| # | Tool | Used for | Stages |
|---|---|---|---|
| R1 | NDA playbook ("NDA Guide (Deal Management)") + "Name Swap Test" guide | NDA positions | 2 |
| R2 | oneNDA templates (English per jurisdiction + approved translations) | First-choice NDA | 2 |
| R3 | Delegated authority page (Confluence) | Who signs for which Checkout entity | 2, 7 |
| R4 | MCC guide + MCC risk list | Appetite, risk rating, AML, AFT mandate, scheme and TPA approvals | 1, 4 |
| R5 | MAC slides (Minimum Acceptance Criteria, 25 high-risk LoBs) + declined LoB list | 7 pre-MAF checks | 4 |
| R6 | Questionnaire master sheets: AML-CFT, platforms (IP Lite / IP Full / Marketplace / SDW / ISV), payouts (PTC, AFT, PTB, URR), crypto, business-model sets | Consolidated pack | 4, 9 |
| R7 | Issuing questionnaires (Corporate Card, Enterprise, Processing; PDFs) | Issuing | 4 |
| R8 | Regional onboarding requirements checklists (NORAM, APAC, MENA, EEA, UK) + `onboarding/requirements-matrix.json` | MAF readiness | 5, 6 |
| R9 | Settlement currencies the MAF supports (Google Doc) + Canada BINs and ICAs (Confluence) | Quote / MAF currencies | 3, 5 |
| R10 | Direct Seller Pre-vet page (Confluence) | Pre-vet rules, UW escalation contacts | 4, 10 |
| R11 | Ironclad CSA walk-through (Confluence) | Contract workflow | 7 |
| R12 | PO Questionnaire Reviewer user guide (Confluence) | Agent use | 9 |
| R13 | TPA Onboarding Guide (Google Sheet) | MENAP MID applications | 8 |
| R14 | Salesforce user guides (Confluence, Highspot; partly out of date) | SF set-up | 1 |
| R15 | Retired pre-vet tracker sheet | Old pre-vet history | 4 |

### 2d. External data sources (sourced by Checkout, not asked of the merchant)

| # | Source | Used for | Stages |
|---|---|---|---|
| E1 | Orbis | Company and shareholding data; MAF prefill | 5, 6 |
| E2 | KYCKR | Registry extracts (EEA, SG, HK, AU) | 5, 6 |
| E3 | Companies House | UK company data, MOA / AOA, officer data | 5, 6 |
| E4 | ACRA (Bizfile) | Singapore | 6 |
| E5 | ASIC | Australia | 6 |
| E6 | NZ Companies Registry | New Zealand | 6 |
| E7 | Local registries / public sources | Elsewhere | 5, 6 |

### 2e. Channels

| # | Channel | Used for |
|---|---|---|
| C1 | Slack (DMs, internal pricing channels, #ask-activation) | Intake, breakglass yes / no, Pricing feedback, Director approvals, chasing |
| C2 | Email | Merchant comms, UW asks, intake, offline quote review |
| C3 | MENA DM mailbox | MID notifications |
| C4 | Calls (alignment call, UW walkthrough, legal-to-legal) | Tool: **TBC** |
| C5 | Deal tracker | **No single tracker today** (10-G4) |

---

## 3. Matrix: teams by stage

● = does work in this stage · ○ = consulted / sometimes · blank = not involved per sources

| Team | 1a Lead→opp / 1b DM intake | 2 NDA | 3 Quote | 4 Pre-vet | 5 MAF | 6 UW | 7 Contract | 8 Config | 9 Payouts | 10 Chase | 11 Go-live |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Merchant | | ● | ● | ● | ● | ● | ● | ○ | ● | ○ | ● |
| BDR | ● (1a only) | | | | | | | | | | |
| Sales | ● | ● | ● | ● | ● | ○ | ● | ● | ○ | ○ | ● |
| Account Management | ○ | ○ | ○ | ○ | | | ○ | | ● | | ● |
| Commercial Director | | ● | | | | | | | | ○ | |
| Partnerships | ○ | | | | | | | | | | |
| Deal Management | ● (1b only) | ○ NDA DSR | ● | ● | ● | ● | ● | ● | ● | ● | ● |
| DM leadership | | | | | | | | | | ● | ○ |
| Salesforce support | ○ | | | | | | | | | | |
| Pricing team / margin approvers | | | ● | | | | ○ | | | ○ | |
| Strategic Pricing | | | ● | | ○ | | | | | ○ | |
| Pricing Product | | | ○ | | | | | | | | |
| Billing (manual) | | | ○ | | | | | | | | |
| Legal | | ○ | ○ | | | ○ | ● | | | ○ | |
| Legal Operations | | | | | | | ○ | | | | |
| Checkout signatory | | ● | | | | | ● | | | | |
| Underwriting | | | | ● | ● | ● | ○ | ○ | ● | ○ | ○ |
| Compliance / Commercial Compliance | | | | TBC | | ● | | | ○ | ○ | ○ |
| MLRO | | | | ○ | | ○ | | | ● | ○ | |
| Payouts team | | | | ○ | | | | | ● | ○ | |
| Visa / Mastercard | | | | TBC | | ○ | | | ● | | |
| Activation | | | | | ● | | | | | ○ | |
| Merchant Configuration | ○ | | | | ○ | | | ● | ● | ○ | ○ |
| Solutions Engineers | ○ | | | | | | | ● | | ○ | ● |
| Integration Engineers | TBC | TBC | TBC | TBC | TBC | TBC | TBC | TBC | TBC | TBC | TBC |
| Product / Marketing | | | | | | | ○ | | | | |
| Financial Partnership (MENAP) | | | | | | | | ● | | | |
| TPA / local acquirer | | | | | | | | ● | | | |
| Finance | | | | | | | | | | | TBC |

## 4. Matrix: tools by stage

| Tool | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Salesforce accounts / opps / D&B | ● | | ● | ● | ● | | ● | | | ● | ● |
| Salesforce DSRs | ● | ● | ● | ● | | | | | | ● | |
| Salesforce Quote to Cash | | | ● | ● | ● | | | ● | ● | | ● |
| Salesforce Application Form (MAF) | | | | | ● | | | | | | |
| DocuSign | | ● | | | | | ○ | | | | |
| CAT | ● | | | | ● | | | ● | ● | | ● |
| Genesis | ○ | | | ○ | ● | ● | ● | ● | | ● | ● |
| RA tool | | | | | ● | ● | | | | | |
| Arcstack dashboard / legacy MAF link | | | | | ● | ● | | | | | |
| Onfido | | | | | ● | ● | | | | | |
| Ironclad | | | | | | | ● | | | ● | |
| Payouts case | | | | ○ | | | | | ● | | |
| Breakglass MCR | | | | | | | | ● | | ● | |
| CYBS / MPGS / NPG | | | | | | | | ● | | | |
| Gemini Gem (NDA) | | ● | | | | | | | | | |
| Glean PO Questionnaire Reviewer | | | | ● | | | | | ● | | |
| Glean Financial Partnership agent | | | | | | | | ● | | | |
| MCC risk list / MCC guide / MAC | ● | | ● | ● | | | | | | | |
| Questionnaire master sheets | | | | ● | | ● | | | ● | | |
| Regional requirements checklists | | | | | ● | ● | | | | | |
| Orbis / KYCKR / registries | | | | | ● | ● | | | | | |
| Confluence / Highspot | ● | ● | | ● | | | ● | | ● | ● | |
| TPA Onboarding Guide | | | | | | | | ● | | | |
| Slack | ● | ● | ● | | ● | ● | ● | | | ● | |
| Email | ● | ● | ● | ● | ● | ● | ● | | ● | ● | |
| MENA DM mailbox | | | | | | | | ● | | | |

---

## 5. End-to-end process

Format: **# · Step · Who · Tools · Output.** DM steps in bold.

The process is sequential. Stage 1a and the oneNDA part of Stage 2 are Commercial
only; **DM enters when the opportunity reaches Propose / Trade, or the NDA is signed**
(the DM entry gate). BDR and DM do not work side by side.

### Stage 1a — Lead to opportunity (Commercial only, before DM)
Starts: lead comes in. Ends: opportunity exists and is heading to Propose / Trade.

| # | Step | Who | Tools | Output |
|---|---|---|---|---|
| 1.1 | Convert lead, create first account | BDR | SF accounts, D&B search | Account |
| 1.2 | Discover + Explore with merchant | Sales | SF opportunity | Merchant needs |
| 1.3 | Create one account + opportunity per legal entity | Sales (AM for managed cross-sell) | SF accounts, opportunities | NB or NB Cross-sell opp |
| 1.4 | Tell Partnerships if partner-sourced | Sales | Email / Slack | Partner tagged |
| → | Next: Stage 2 NDA | | | |

### ▶ DM entry gate
Opportunity reaches Propose / Trade, or NDA signed → Commercial loops DM in.

### Stage 1b — DM deal intake
Starts: DM entry gate. Ends: structure correct, tier known, routed on.

| # | Step | Who | Tools | Output |
|---|---|---|---|---|
| 1.5 | Loop DM in | Sales | SF DSR, Slack or email | Request routed by owner's region |
| 1.6 | **Assign self; check deal is DM scope** | DM | SF opportunity | DM on opp |
| 1.7 | **Account check** (tier, legal name, region, alias + secure merchant no., client ID, currency, org structure) | DM | SF, CAT | Fix list |
| 1.8 | **Opportunity check** (type, name, close date, MCC / risk, products, quote, MENAP gateway vs acquiring) | DM | SF, MCC guide | Fix list |
| 1.9 | Fix errors | Sales; Salesforce support (alias); MC (CAT) | SF, CAT | Correct structure |
| 1.10 | **Alignment call** | DM + Sales | Call (TBC) | Org chart, roles agreed |
| 1.11 | **Route on**: no / wrong quote → 3; quote OK → 4 + 5; MRO / PayFac → start pre-vet now | DM | SF | Next stage |

### Stage 2 — NDA (before the DM entry gate)
Starts: commercials need sharing. Ends: signed NDA on the DSR → DM entry gate.
oneNDA steps are Commercial's. Steps 2.4–2.9 are DM's NDA DSR support, which the Step 2
doc places with DM: **TBC whether this happens before DM joins the deal.**

| # | Step | Who | Tools | Output |
|---|---|---|---|---|
| 2.1 | Offer English oneNDA (or approved translation) | Sales | oneNDA, DocuSign in SF | Sent |
| 2.2 | Merchant signs as is → 2.8 / wants changes → Special Conditions by email / insists on own NDA | Merchant | Email | — |
| 2.3 | Raise NDA DSR with merchant NDA | Sales | SF NDA DSR | DSR |
| 2.4 | **Check oneNDA pushed; valid reason to use theirs** | DM | DSR | Go / push oneNDA |
| 2.5 | **Format, language, mutuality checks** | DM | Word, Name Swap Test | Pass / reject |
| 2.6 | **Gem review; check entity, law, courts** | DM | Gemini Gem, NDA playbook | Red flags, markups, email |
| 2.7 | Red flags: minor → Director risk-accepts; major → Sales decides push back or Director; pushback via tracked changes | DM, Sales, Commercial Director, Merchant | Word, email, Slack | Agreed NDA |
| 2.8 | **Signature** (signatory per delegated authority) | DM, Checkout signatory, Merchant | DocuSign, delegated authority page | Signed |
| 2.9 | **Save to DSR; tell Commercial** | DM | SF NDA DSR | Commercials can be shared |

### Stage 3 — Quote and pricing (standard + breakglass)
Starts: opp past Explore. Ends: quote Presented / Accepted.

| # | Step | Who | Tools | Output |
|---|---|---|---|---|
| 3.1 | Industry, LoB (MCC auto-fills), currency, volumes | Sales | SF opportunity | Risk settings |
| 3.2 | Create + configure quote (region, classification, billing currency, BIN sponsor US, products) | Sales | Quote to Cash | Draft quote |
| 3.3 | **Foundation check** (region, CoI, Checkout legal entity, classification, setup type, billing currency, BIN sponsor) | DM | Quote to Cash | Fix list |
| 3.4 | **Product check** (settlement currencies, products, payouts, MMB vs MAC, client-level tiering) | DM | Quote to Cash, MAC, settlement currency doc | Fix list |
| 3.5 | Custom terms? → Breakglass 3B | Sales + DM | — | — |
| 3.6 | Move to Needs Review; submit with comments | Sales | Quote to Cash | In Review |
| 3.7 | Approve (Tier 1 Gold → Pricing team; others → margin approvers); feedback on Slack | Pricing / approvers, DM liaises | Quote to Cash, Slack | Approved + quote PDF |
| 3.8 | Present: via SF, or **offline PDF by email (always Tier 1 Gold)** | Sales / DM | Quote to Cash, email | Presented |
| 3.9 | Accept / deny | Merchant | Quote to Cash | Accepted → MAF unlocked |

**3B Breakglass sub-flow**

| # | Step | Who | Tools | Output |
|---|---|---|---|---|
| 3B.1 | Raise breakglass DSR (quote in Draft) | Sales | SF breakglass DSR | DSR |
| 3B.2 | **Get full context** | DM | Slack / call | What and why |
| 3B.3 | **Generate PDF** | DM | Quote to Cash (Generate PDF) | Draft PDF |
| 3B.4 | **Assess complexity** (1 cosmetic · 2 standard terms · 3 bespoke / legal · 4 global quote >3 entities · 5 separate billing per entity) | DM | — | Teams needed |
| 3B.5 | **Align teams** | DM + Legal, Pricing, Strategic Pricing, Pricing Product, Billing | Slack, email | Agreed wording |
| 3B.6 | **Amend PDF; explicit Commercial yes on Slack** | DM, Sales | PDF, Slack | Final PDF |
| 3B.7 | **Upload proof; move to Needs Review (not submit)** | DM | Quote to Cash | → 3.6 |

### Stage 4 — Pre-vets and questionnaires
Starts: LoB / MCC / model known, before MAF. Ends: positive pre-vet + one pack sent.

| # | Step | Who | Tools | Output |
|---|---|---|---|---|
| 4.1 | **Confirm business model** (direct seller vs platform / PayFac / marketplace / SDW / MoR); existing merchant → change request route | DM + Sales | SF | Route |
| 4.2 | **MCC risk list lookup** (appetite, rating, AML, AFT mandate, scheme + TPA approvals) | DM | MCC risk list | Recorded (no decision) |
| 4.3 | **7 MAC checks** | DM + Sales | MAC slides, declined LoB list | Yes / no |
| 4.4 | Pre-vet needed? (mandatory / encouraged / optional / no) | DM + Sales | Pre-vet Confluence page | Decision |
| 4.5 | Raise pre-vet DSR, every field complete | Sales (DM helps) | SF Direct Seller Pre-vet / Platform UW Pre-screen DSR | Case in regional queue |
| 4.6 | Review; outcome positive / neutral / negative (SLA 1–2 days) | Underwriting | SF DSR | Outcome on DSR |
| 4.7 | **Pick questionnaires** (AML, platform, payouts, crypto, issuing, business model) | DM (UW advises) | Master sheets, MCC list, quote | List |
| 4.8 | **Build one de-duplicated pack** | DM | Google Sheets / Excel, PDFs | Pack |
| 4.9 | **Send; record outcome + pack on DSR; give link to "onboarding team" (TBC)** | DM (or Sales if DM not in contact) | Email, SF DSR | → Stage 5 |
| 4.10 | Scheme registrations / TPA / bank partner approvals named by MCC list | **TBC: Compliance / Schemes to define** | TBC | TBC |

### Stage 5 — MAF
Starts: structure correct, quote Presented / Accepted. Ends: submitted, IDs checked, UW asks consolidated.

| # | Step | Who | Tools | Output |
|---|---|---|---|---|
| 5.1 | **Prerequisite check** | DM | SF, Quote to Cash | Go / fix |
| 5.2 | **Confirm Bespoke MSA Yes / No with Sales** (can't be undone) | DM + Sales | — | Contract route |
| 5.3 | Raise MAF (region → opp details → new / existing client → quote → contact → verify) | DM (Full DM) / Sales | SF Application Form, CAT (client ID) | Application no. |
| 5.4 | **Prefill from public data (Full DM)** | DM | Orbis, KYCKR, registries, Genesis (prior apps) | Prefilled MAF |
| 5.5 | Send: legacy link (UK / EEA) or dashboard invite (US, CA, BR, standalone) | DM / Sales | Legacy MAF, Arcstack dashboard | Sent |
| 5.6 | **Confirm receipt; chase** | DM | Email, Slack #ask-activation | — |
| 5.7 | Complete + submit; bank details per settlement currency; accept online terms if No | Merchant | MAF, Onfido (auto ID check) | Submitted |
| 5.8 | Case created; underwriter assigned | System / UW | Genesis or RA tool | UW case |
| 5.9 | **Check bespoke flag; client / entity IDs; draft in CAT** | DM | CAT, Genesis | Fix via MC + Sales |
| 5.10 | **Consolidate UW's first asks (email + dashboard)** | DM | Email, dashboard | One set of asks |
| 5.x | Blocked (wrong CoI / unsupported currency): terminate MAF → terminate opp → new opp → new quote (Strategic Pricing pushes) → new MAF | DM, Sales, Strategic Pricing, Activation | SF | Re-raised MAF |

### Stage 6 — Underwriting
Starts: UW picks up case. Ends: decision + conditions checked.

| # | Step | Who | Tools | Output |
|---|---|---|---|---|
| 6.1 | Pick up case | Underwriter | Genesis / RA tool | — |
| 6.2 | **Give context (call for Tier 1 Gold); flag Compliance / Legal need** | DM | MAF commentary box, email, Slack, call | UW briefed |
| 6.3 | Initial review, KYB / KYC | Underwriting | Genesis, Onfido, registries, Orbis, KYCKR, regional checklists | Asks to DM |
| 6.4 | **Answer what DM knows; correct data; propose policy exceptions** | DM | Email | Fewer merchant asks |
| 6.5 | **Consolidate to 1–2 messages, with reasons** | DM (Full DM) / Sales | Email | Merchant ask |
| 6.6 | Respond | Merchant | Email / dashboard | Docs |
| 6.7 | **Quality-check response; pass to UW** (loop 6.4–6.7) | DM | Genesis, email | — |
| 6.8 | Special approvals | Compliance, Commercial Compliance, MLRO, Legal | **TBC** | Approval |
| 6.9 | Decision: approved / with conditions / declined; reserves set by UW only | Underwriting | Genesis | Decision |
| 6.10 | **Check conditions vs go-live date with Sales** | DM + Sales | — | → Stage 7 |
| 6.11 | **Update merchant every 3–4 days throughout** | DM | Email | — |

### Stage 7 — Merchant contracts (in parallel with 3–6)
Starts: contract type chosen. Ends: signed, archived, in Genesis.

| # | Step | Who | Tools | Output |
|---|---|---|---|---|
| 7.1 | **Online terms or bespoke CSA (always bespoke for Tier 1 Gold)** | DM + Sales | MAF Bespoke MSA flag | Route |
| 7.2 | **Raise CSA + accession agreements** (link right opp; pricing schedule PDF) | DM | Ironclad, SF | Workflow |
| 7.3 | **Loop in Legal, UW (reserves, JSL), Pricing (MMB), Product, Marketing** | DM | Slack, Ironclad | Positions |
| 7.4 | **Send draft** | DM | Ironclad / email | Draft out |
| 7.5 | Redlines → upload to workflow → Legal review → legal-to-legal call if needed | Merchant, Legal, DM | Ironclad, call | Agreed text |
| 7.6 | **Check UW conditions reflected; approve; act as Signature Coordinator** | DM | Ironclad (or DocuSign) | Signature packet |
| 7.7 | Sign (CSA before AA) | Merchant, Checkout signatory | Ironclad / DocuSign | Signed |
| 7.8 | **Archive; upload to Genesis with signing details** | DM | Ironclad, Genesis | → Stage 8 |

### Stage 8 — Pricing configuration
Starts: contract signed + Genesis approved. Ends: entity live under right client.

| # | Step | Who | Tools | Output |
|---|---|---|---|---|
| 8.1 | **Check breakglass or not** | DM | Quote to Cash | Route |
| 8.2a | Automated: pricing flows to CAT; MC activates | MC | Quote to Cash → CAT | — |
| 8.2b | **Breakglass: raise MCR with quote + changes (can be early)** | DM | Breakglass MCR | MCR |
| 8.3 | Agree what can be configured | Sales, SE, MC (DM coordinates) | CAT | Scope |
| 8.4 | **Support MC; fix client / TG ID errors** | DM, MC | CAT | — |
| 8.5 | Configure, set live, share entity ID | MC | CAT | Entity live |
| 8.6 | **Confirm entity under right client** | DM | CAT | → Stage 11 |

**8M MENAP gateway-only (start as soon as route known)**

| # | Step | Who | Tools | Output |
|---|---|---|---|---|
| 8M.1 | Checkout in flow of funds? No → gateway-only | DM, Sales, Financial Partnership | — | Route |
| 8M.2 | Confirm country, contracting entity, TPA, MID type (CYBS / MPGS / NPG) | DM, Financial Partnership | Glean FP agent, TPA Onboarding Guide | — |
| 8M.3 | Agree applicant; merchant holds TPA bank account | DM, Merchant | — | — |
| 8M.4 | Get application package (no published checklist: 8-G3) | Financial Partnership | TBC | Package |
| 8M.5 | Submit + track (date, TPA owner, SLA) | DM / Merchant | TBC | — |
| 8M.6 | MID issued → MENA DM mailbox → forward to Sales; validate | TPA, MENA DM | MENA DM mailbox | MID |
| 8M.7 | Share MID + billing / rev-share with UW + MC; configure, test | DM, MC, SE | CAT | Ready |

### Stage 9 — MLRO and payouts (PTC, PTB, AFT only)

| # | Step | Who | Tools | Output |
|---|---|---|---|---|
| 9.1 | **Confirm scope; payouts priced on quote** | DM + Sales | Quote to Cash | — |
| 9.2 | **Send PTC / PTB / AFT (+ AML) pack** | DM | Payouts master sheet | Sent |
| 9.3 | Return completed + documents | Merchant | Email | — |
| 9.4 | **Completeness check only; chase gaps** | DM | Glean PO Questionnaire Reviewer | Complete pack |
| 9.5 | To Payouts: new → via UW with MAF; existing → Payouts case (AM; DM for top tier, TBC) | UW / AM / DM | Genesis, Payouts case | — |
| 9.6 | Payouts review | Payouts | TBC | — |
| 9.7 | MLRO approval (UW analyst new; Payouts existing) | UW / Payouts, MLRO | TBC | Approval |
| 9.8 | Scheme submission (7–14 days); questions via Sales + DM to merchant | Payouts, Visa, Mastercard, Sales, DM | TBC | Approval |
| 9.9 | Confirm to Sales; MC sets up from quote pricing | Payouts, MC | CAT | Payouts configured |

### Stage 10 — Escalations and chasing (runs across every stage)

| # | Step | Who | Tools | Output |
|---|---|---|---|---|
| 10.1 | **Track every open item** (holder, sent date, SLA, close + go-live dates) | DM | Tracker: **none today** (10-G4), DSR | — |
| 10.2 | **Stuck (past SLA) or at risk?** | DM | — | — |
| 10.3 | **Inside SLA: give context** | DM | Slack / email | — |
| 10.4 | **Past SLA: chase owner with context template** | DM (bot can draft) | Slack / email | Answer or date |
| 10.5 | **No answer: escalate to lead** | DM | TBC per team | — |
| 10.6 | Still blocked / date at risk: DM leadership | DM leadership (TBC) | TBC | Owner + date |
| 10.7 | **Record; update Sales + merchant** | DM | DSR / tracker | — |

### Stage 11 — Go-live and handoff to AM

| # | Step | Who | Tools | Output |
|---|---|---|---|---|
| 11.1 | Entity live in CAT, under right client | MC, DM | CAT | — |
| 11.2 | **Go-live checks**: UW approved + conditions; quote Accepted; contract signed + in Genesis; payouts set up; approval-specific set-up (country blocks, card rules); all open items closed | DM | Genesis, SF, CAT, Ironclad | Go / hold |
| 11.3 | Test transaction per entity / MID | SE + Merchant (IE: **TBC**) | TBC | Pass |
| 11.4 | Merchant goes live (USD 100k TPV / month recorded on opp) | SE, Merchant | SF opportunity (Finance Go Live) | Live |
| 11.5 | Watch first weeks; DM takes back UW / Compliance / MC issues | SE, DM | TBC | — |
| 11.6 | Sales owns account for 3 months | Sales | SF | — |
| 11.7 | **Brief Commercial** (live scope, open conditions, ongoing reviews) | DM | Email / call | Brief |
| 11.8 | Hand merchant to AM | Sales | SF | AM owns |

---

## 6. Gaps and TBC list

### To fill in by team
| Team | What they need to add or check |
|---|---|
| **Underwriting** | SLAs for first review and replies; regional lead escalation contacts; Americas named underwriter; final mandatory pre-vet list; regional checklist owner |
| **Compliance / Commercial Compliance / MLRO** | Their own steps, owners, systems and SLAs (Stages 4, 6, 9, 11); periodic review set-up; escalation contacts |
| **Payouts and Schemes** | Payouts case system; review and MLRO SLAs; scheme registration steps from the MCC list (Stage 4); escalation contact |
| **Solutions Engineers** | Steps beyond config approval, testing and first-weeks monitoring; tools; when SE joins the deal |
| **Integration Engineers** | Everything: steps, tools, stages, owners (not in any source doc) |
| **Merchant Configuration** | MCR system; SLA; "config complete" notification (8-G2) |
| **Legal** | Review SLA; playbook update (2-G1, 2-G2); Germany entity (2-G3) |
| **Pricing / Strategic Pricing** | Approval SLA; escalation contacts |
| **Financial Partnership** | MID application checklist (8-G3); TPA SLAs |
| **Onboarding Products** | Downstream steps for APMs, VAS, FX, disputes, Issuing, crypto, platforms; any products not listed |
| **DM leadership** | Tier scope of Full DM (Tier 1 Gold vs Tier 1/2); escalation leadership (10-G2); who the "onboarding team" in 4.9 is; deal tracker (10-G4) |
| **Finance / Salesforce** | Finance Go Live rule (C5); Japan settlement currencies |

### Known gaps (from the source docs)
1-G1 to 1-G7 · 2-G1 to 2-G5 · 3-G1 to 3-G8 · 4-G1 to 4-G8 · 5-G1 to 5-G10 · 6-G1 to 6-G6 ·
7-G1 to 7-G3 · 8-G1 to 8-G3 · 10-G1 to 10-G6 · 11-G1. Full text of each is in the
matching step doc.
