# Figma prompt: Deal Management process map (SF account to AM handoff)

Source: Adnan's 11 Deal Management process docs (Steps 1 to 11), read 16 Dec 2026.
Classification: Internal. Roles only, no merchant data.

How to use: paste **Part A** first to build the board. If Figma's AI limits prompt
length, paste Part A on its own, then each stage block in Part B one at a time
("Add this stage to the board: ..."). Part C covers the cross-cutting pieces.

---

## PART A: Board brief and layout

You are doing proper process mapping. Build a FigJam swimlane process map of
Checkout.com's Deal Management (DM) deal lifecycle, from Salesforce account set-up to
handoff to Account Management. It is for a new Head of Onboarding Products, so it must be
crisp, scannable and accurate.

**Rule for unknowns:** do not invent anything. If an owner, tool, SLA, contact or step is
not given below, put a yellow "TBC" tag on it. Never fill a gap with a guess.

**Layout**
- The process is sequential, not side by side. Left to right, these stage columns, in
  this order, each with a numbered header (numbers follow the source docs):
  1a Lead to opportunity (Commercial only) | 2 NDA |
  **▶ DM ENTRY GATE** |
  1b DM deal intake | 3 Quote & Pricing (Standard + Breakglass) |
  4 Pre-vets & Questionnaires | 5 Merchant Application Form (MAF) | 6 Underwriting |
  7 Merchant Contracts | 8 Pricing Configuration | 9 MLRO & Payouts |
  11 Go-live & Handoff to AM.
- **DM entry gate:** a full-height vertical divider between "2 NDA" and "1b DM deal
  intake", labelled "DM enters here: opportunity reaches Propose / Trade, or NDA signed".
  Everything left of the gate is Commercial's work (BDR, Sales). The Deal Management lane
  is EMPTY left of the gate, except the one NDA DSR box described in Stage 2. BDR and DM
  boxes must never sit in the same column.
- Step 10 (Escalations & Chasing) is NOT a column: draw it as a thin band under the
  columns, starting at the DM entry gate and running to Step 11.
- Under the column headers, one row per stage with these fixed fields, same order in every
  column: **Starts when | Ends when | DM owns | Tools | Teams involved | Key decisions |
  Hands off to | Known gaps | TBC**.
- Top to bottom: swimlanes, one per actor:
  1. Merchant
  2. Commercial (BDR / Sales / AM)
  3. Deal Management
  4. Underwriting
  5. Compliance / MLRO
  6. Payouts & Card Schemes (Visa, Mastercard)
  7. Legal
  8. Pricing (Pricing team, Strategic Pricing, Pricing Product, Billing)
  9. Merchant Configuration
  10. Solutions Engineers (SE) — partly mapped
  11. Integration Engineers (IE) — **placeholder lane, mark "To be added: IE" with a sign
      icon. Leave empty.**
  12. Financial Partnership / TPA (MENAP gateway only)
  13. Products overlay (see Part C)
- Process boxes sit in the lane of the team that does the step. Arrows show hand-offs
  between lanes. Diamonds for decisions. Show parallel work with a "runs in parallel"
  bracket.

**Visual style**
- Clean, lots of white space, one font, sentence case, short box labels (max 8 words).
- Deal Management boxes: dark fill (navy/near-black) with white text. All other teams:
  light fill in one colour per lane.
- Decision diamonds: white with dark outline.
- Known gaps: small red sticky with the gap ID (e.g. "1-G3").
- TBC: yellow dashed-outline tag reading "TBC".
- "Needs validation by [team]" stamp: purple tag (see Part C).
- Tools: grey pill chips under each box (e.g. "Salesforce", "Ironclad").
- Legend frame top-left: colours, shapes, TBC, gap, validation stamp, tool chip.
- Title frame: "Deal Management process map: SF account to AM handoff — DRAFT v0.1,
  Internal". Add "Owner: TBC" and "Last validated: TBC".

**Layout rules: no overlaps, no cut-off text (apply to every part you add)**
- Every box auto-sizes to fit its full text. Never truncate, shrink below 14 pt, or use
  "…". If a label is too long, make the box taller, not the text smaller.
- Leave at least 40 px between any two boxes, chips, stickies or tags, and at least
  60 px between columns. Make each lane tall enough for its tallest box plus its chips.
- No object sits on top of another. Tool chips go directly under their box, inside the
  same lane. Gap stickies, TBC tags and validation stamps go in the top-right corner
  margin of the box they belong to, never over text or another box.
- Connectors: right-angle (elbow) lines only, routed through the white space between
  boxes. No connector crosses through a box, a label or another connector's label. Where
  two connectors must cross, use a line jump. Connectors entering the same box use
  different sides or are spaced apart; never stack them on one another.
- Arrow labels sit beside the line, not on top of it, and never touch a box.
- Long flows inside one column wrap downwards in the same lane, with a clear arrow,
  rather than spilling into the next column.
- Swimlane titles are pinned on the left and stay fully visible; column headers stay
  fully visible across the top.
- When finished, check the whole board: if any text is clipped, covered or overlapping,
  or any line overlaps another line or a box, move things apart and fix it before
  stopping.

**Service levels to show (as a toggle or note on the DM lane)**
- Full DM service: Tier 1 Gold, DM runs the deal end to end.
- Ad hoc: other tiers, DM does the pieces Commercial asks for.
- Under USD 12.5k EMNR: DSR support only for NDAs, breakglass and Ironclad.
- Flag: docs say "Tier 1 Gold" in some steps and "Tier 1/Tier 2" in others (Steps 1, 8,
  9). Mark the tier scope **TBC**.

---

## PART B: Stage blocks

### Stage 1a — Lead to opportunity (Commercial only, before DM)
- Starts when: a lead comes in.
- Ends when: the opportunity exists and is moving towards Propose / Trade. DM is not on
  the deal yet.
- Flow (Commercial lane only): BDR converts lead and creates the account → Sales takes
  over the account → Sales runs Discover and Explore with the merchant → Sales creates one
  account per legal entity + opportunity (New Business, or New Business Cross-sell) →
  Sales tells Partnerships if partner-sourced → next: Stage 2 NDA.
- Tools: Salesforce (accounts, opportunities, D&B search).
- Teams: BDR, Sales, AM (cross-sell on managed accounts), Partnerships.
- Gaps: 1-G2 SF set-up errors; 1-G4 secure merchant number copied by hand; 1-G5 out of
  date guides.

### Stage 1b — DM deal intake (first stage after the DM entry gate)
- Starts when: the opportunity reaches Propose / Trade, or the NDA is signed, and
  Commercial loops DM in (DSR, Slack or email).
- Ends when: DM assigned, account and opportunity correct in Salesforce, tier known,
  deal routed to Step 3 (no/wrong quote) or Steps 4 + 5 (quote correct).
- Flow: Commercial loops DM in → DM assigns self →
  DM account check (tier, legal entity name, region = country of incorporation, CKO
  Merchant / secure merchant number, client ID, currency, org structure) → DM opportunity
  check (type, name, close date, MCC / risk settings, products, quote, MENAP: gateway or
  acquiring) → Decision "Errors?" yes → Commercial fixes (DM advises; alias errors to
  Salesforce support; CAT errors to Merchant Configuration) → re-check → DM alignment call
  with Commercial → Decision "Quote correct?" → route on.
- Decisions: DM deal or not? New logo or existing merchant? Structure right?
- Tools: Salesforce (DSR, accounts, opportunities, D&B search), CAT, Genesis, Slack, email.
- Teams: Sales, DM, Salesforce support, Merchant Configuration.
- Gaps: 1-G1 no single intake channel; 1-G3 no SF↔CAT back-sync; 1-G6 DSR routing by
  owner location; 1-G7 no pick-up SLA.
- TBC: DM pick-up time; Finance Go Live trigger rule (C5).

### Stage 2 — NDA (before the DM entry gate)
- Starts when: Commercial needs an NDA before sharing commercials, or merchant asks
  Checkout to sign theirs.
- Placement: oneNDA steps sit in the Commercial lane. The merchant's-own-NDA review is a
  single grouped box in the DM lane labelled "DM NDA review (NDA DSR support only, not
  deal entry)". **TBC tag on it: confirm whether DM reviews third-party NDAs before the
  entry gate, as the Step 2 doc says.** The signed NDA's arrow leads to the DM entry gate.
- Ends when: NDA signed by both sides and saved on the NDA DSR.
- Flow: Commercial offers English oneNDA (DocuSign in SF) → Decision "Signs as is?" yes →
  signature. No → merchant's own NDA → Commercial raises NDA DSR → DM checks oneNDA was
  pushed → DM language + mutuality check → DM reviews with Gemini Gem (NDA playbook) →
  Decision "Red flags?" none → signature; minor → Commercial Director risk-accepts; major
  → Commercial decides push back or Director approval → pushback markup + email → DM
  arranges signature (signatory per delegated authority) → DM saves to DSR.
- Tools: Salesforce (NDA DSR, DocuSign), oneNDA templates, Gemini Gem, Word, Confluence
  (delegated authority).
- Teams: Commercial, DM, Commercial Director, Checkout signatory, merchant. Legal owns
  the playbook only, not reviews.
- Gaps: 2-G1 playbook still says escalate to Legal; 2-G2 no minor/major definition;
  2-G3 Germany entity (SAS vs GmbH); 2-G5 Director approvals not recorded.
- TBC: Germany contracting entity; full list of approved oneNDA translations.

### Stage 3 — Quote & Pricing (Standard + Breakglass)
- Starts when: opportunity past Explore; Commercial opens the quote.
- Ends when: quote at Presented or Accepted (unlocks the MAF).
- Flow: Commercial sets industry / LoB (MCC auto-fills) → Commercial creates and
  configures quote → DM foundation check (region, country of incorporation, Checkout
  legal entity, merchant classification, account setup type, billing currency, BIN
  sponsor US) → DM product check (settlement currencies, products, payouts, MMB, client
  level tiering) → Decision "Custom terms?" yes → Breakglass sub-flow → Needs Review →
  Commercial submits for approval → Pricing team (Tier 1 Gold) or margin approvers →
  Approved → Present (Salesforce, or offline PDF for Tier 1 Gold) → Accepted → Step 5.
- Breakglass sub-flow (draw as an inset): Commercial raises breakglass DSR (quote in
  Draft) → DM gets context → DM generates PDF → DM assesses complexity (1 cosmetic, 2
  standard terms, 3 bespoke/legal, 4 global quote >3 entities, 5 separate billing per
  entity) → DM aligns teams (Legal, Pricing Product, Strategic Pricing, Billing) → DM
  amends PDF → Commercial explicit yes on Slack → DM uploads proof → Needs Review.
- Tools: Salesforce Quote to Cash, breakglass DSR, Slack.
- Teams: Commercial, DM, Pricing / approvers, Strategic Pricing, Pricing Product, Legal,
  Billing.
- Gaps: 3-G1 offline review blocks Presented and the MAF; 3-G2 MAF copies CoI from quote;
  3-G5 settlement currencies cannot be removed; 3-G7 breakglass DSR lacks context.
- TBC: approval SLA; meaning of some quote statuses ("inferred, to confirm" in source).

### Stage 4 — Pre-vets & Questionnaires
- Starts when: Commercial knows LoB, MCC and business model; ideally during Step 3,
  always before the MAF.
- Ends when: positive pre-vet recorded on the DSR (if needed) and one consolidated
  questionnaire pack sent.
- Flow: DM + Commercial confirm business model (direct seller or platform) → DM checks
  MCC risk list → DM + Commercial run 7 MAC checks → Decision "Pre-vet needed?"
  (mandatory / encouraged / optional / no) → Commercial raises pre-vet DSR (Direct Seller
  Pre-vet or Platform UW Pre-screen) → Underwriting outcome: positive / neutral (fix and
  re-raise) / negative (stop) → DM picks questionnaires → DM builds one de-duplicated
  pack → DM sends and records on DSR → Step 5.
- Tools: Salesforce DSR, MCC risk list, MAC slides, questionnaire master sheets,
  Confluence.
- Teams: Commercial, DM, Underwriting (regional queue), merchant.
- Gaps: 4-G1 outcomes by email; 4-G2 no questionnaire picker; 4-G3 overlapping
  questions; 4-G4 pre-vet lists differ from Confluence; 4-G5 MAC slides access.
- TBC: final mandatory pre-vet list (crypto regions, pharmacies, previously declined).
  **Compliance and schemes checkpoints here are not mapped: mark TBC** (scheme
  registrations, TPA / bank partner approvals named by the MCC risk list).

### Stage 5 — MAF
- Starts when: account/opportunity correct, quote Presented or Accepted, pre-vets done
  or under way.
- Ends when: merchant submitted, UW case created, client/entity IDs checked, UW's first
  asks consolidated.
- Flow: DM prerequisite check → DM confirms Bespoke MSA Yes/No with Sales → raise MAF in
  Salesforce (DM for Tier 1 Gold, otherwise Commercial) → DM prefills from public data
  (Tier 1 Gold) → send to merchant (legacy shareable link: UK/EEA; dashboard MAF via
  Arcstack: US, Canada, Brazil, standalone) → DM confirms receipt and chases → merchant
  completes and submits → DM checks client/entity IDs in CAT → DM consolidates UW's first
  asks → Step 6.
- Tools: Salesforce (Application Form tab), Arcstack dashboard, legacy MAF link, Orbis,
  Kyckr, Genesis, RA tool, CAT, Slack #ask-activation.
- Teams: DM, Commercial, merchant, Activation, Strategic Pricing (re-raise),
  Underwriting, Merchant Configuration.
- Gaps: 5-G1 any settlement currency allowed on quote; 5-G4 online terms can't be
  removed; 5-G5 dashboard invite can't be resent; 5-G6 UW asks via two channels.
- TBC: Japan supported settlement currencies.

### Stage 6 — Underwriting
- Starts when: MAF submitted and underwriter assigned (or pre-vet raised).
- Ends when: decision given and any approval conditions checked with Commercial and the
  merchant.
- Flow: UW picks up case → DM gives context (call for Tier 1 Gold) → UW initial review +
  KYB/KYC → UW asks to DM → DM answers what it knows / corrects data / proposes policy
  exceptions → DM consolidates remaining asks (1–2 messages) → merchant responds → DM
  checks quality and passes to UW → loop → Compliance / MLRO / Legal approvals where
  needed → Decision: approved / approved with conditions / declined.
- Tools: Genesis, RA tool, email, Slack, regional onboarding checklists.
- Teams: DM, Underwriting, Commercial, Compliance, MLRO, Legal, merchant.
- Gaps: 6-G1 no tracker of open asks; 6-G2 Americas underwriter; 6-G3 regional checklists
  not compliance-approved; 6-G4 no UW SLA; 6-G6 regulatory changes not cascaded.
- TBC: UW SLA; Americas named underwriter; **Compliance's own steps, owners and SLAs
  (stamp: "Compliance to validate").**

### Stage 7 — Merchant Contracts (runs in parallel with Steps 3–6)
- Starts when: MAF raised and contract type chosen, or earlier if a large merchant wants
  a draft.
- Ends when: signed by both sides, Ironclad workflow archived, signed copy in Genesis.
- Flow: Decision "Online terms or bespoke?" (Bespoke MSA flag on MAF; always bespoke for
  Tier 1 Gold) → DM raises CSA (+ accession agreements) in Ironclad → DM loops in Legal,
  UW (reserves, JSL), Pricing (MMB), Product, Marketing → send draft → negotiate (redlines
  into Ironclad, Legal review, legal-to-legal call) → DM checks UW conditions are in the
  contract → DM as Signature Coordinator → signature (CSA before AA) → archive → upload
  to Genesis.
- Tools: Ironclad, DocuSign, Genesis, Salesforce, Slack.
- Teams: DM, Commercial, Legal, Underwriting, Pricing, Product, Marketing, Checkout
  signatory, merchant.
- Gaps: 7-G1 online terms seen late; 7-G2 Ironclad CC limit; 7-G3 no Genesis case for RA
  tool merchants.
- TBC: Legal review SLA.

### Stage 8 — Pricing Configuration
- Starts when: contract signed and Genesis case approved. MENA gateway-only: start MID
  application as soon as the route is known.
- Ends when: entity live in CAT and DM confirms it sits under the right client ID.
- Flow: Decision "Breakglass quote?" no → automated Quote to Cash → CAT, MC activates;
  yes → DM raises breakglass MCR with quote → Sales + SE + MC agree what can be
  configured → MC configures manually. DM supports MC, fixes client ID / TG ID errors →
  MC sets entity live, shares entity ID → DM confirms right client.
- MENAP inset: Decision "Checkout in the flow of funds?" no → gateway-only → confirm
  country, TPA and MID type (CYBS, MPGS, NPG for KSA) → agree applicant (merchant must
  hold a TPA bank account) → application package from Financial Partnership → submit and
  track → MID arrives in MENA DM mailbox → validate → share with UW + MC → configure,
  test, live.
- Tools: Salesforce Quote to Cash, CAT, breakglass MCR, Financial Partnership Glean
  agent, TPA Onboarding Guide, MENA DM mailbox.
- Teams: DM, Merchant Configuration, Sales, Solutions Engineers, Financial Partnership,
  TPA.
- Gaps: 8-G1 every breakglass is manual; 8-G2 no "config complete" notification; 8-G3
  no published MID checklist.
- TBC: MC SLA; TPA SLAs.

### Stage 9 — MLRO & Payouts (only if PTC, PTB or AFT in scope; runs alongside 6–8)
- Starts when: payouts on the quote (or confirmed for an existing merchant) and
  questionnaires sent.
- Ends when: schemes approved, Payouts confirmed to Commercial, MC set up payouts from
  quote pricing.
- Flow: DM confirms scope with Commercial and checks payouts priced on quote → DM sends
  PTC / PTB / AFT (+ AML) pack → merchant returns → DM completeness check with PO
  Questionnaire Reviewer agent (completeness only, not correctness) → to Payouts (new
  merchant: via UW with the MAF; existing: AM raises Payouts case, DM for top-tier) →
  Payouts review → MLRO approval (UW analyst for new, Payouts for existing) → Payouts
  submits to Visa / Mastercard (7–14 days) → scheme questions via Commercial + DM → loop →
  approved → MC configures.
- Tools: Glean PO Questionnaire Reviewer agent, payouts master sheet, Payouts case,
  Salesforce Quote to Cash, CAT.
- Teams: DM, Commercial / AM, Underwriting, Payouts, Compliance (MLRO), Visa, Mastercard,
  MC.
- Gaps: 4-G7 no record of DM check or AML waiver; 4-G8 DM not always copied on scheme
  feedback; Payouts escalation contact not set.
- TBC: Payouts SLA; MLRO SLA; which tier DM raises the Payouts case for (Tier 1 Gold vs
  Tier 1/2). **Stamp: "Payouts, MLRO and Schemes to validate".**

### Stage 11 — Go-live & Handoff to AM
- Starts when: entity live in CAT under the right client.
- Ends when: Commercial hands the merchant to AM (DM's part ends earlier).
- Flow: DM go-live checks (UW approved + conditions met, quote Accepted, contract signed
  and in Genesis, payouts set up if in scope, approval-specific set-up such as country
  blocks, all open items closed) → Decision "Anything open?" yes → hold and chase (Step
  10) → SE runs test transaction per entity / MID → merchant live (USD 100k TPV in a
  month recorded on SF opportunity) → SE watches first weeks, DM takes back UW /
  Compliance / MC issues → Sales owns account for 3 months → DM briefs Commercial → 
  Commercial hands to AM.
- Tools: CAT, Salesforce, Genesis.
- Teams: DM, SE, Sales, AM, Underwriting, Compliance, MC.
- Gaps: 11-G1 no standard go-live checklist outside gambling.
- TBC: **SE steps beyond testing and monitoring; all IE steps ("To be added: SE & IE"
  sign).**

---

## PART C: Cross-cutting pieces

**Step 10 band — Escalations & Chasing (under every column)**
- Ladder drawn left to right: Give context (inside SLA) → Chase owner (SLA passed or
  date at risk) → Escalate to team / regional lead → DM leadership → Record + update
  Sales and merchant.
- Rules chips: respect the SLA · context first · find where it's stuck · watch the
  hand-overs · one context message reused · update merchant every 3–4 days.
- Under each column, a small chip: "Chase: [first contact] / Escalate: [lead]". Use what
  is known: Step 2 → Commercial Director; Step 4 → Pre-vet Confluence contacts; Step 5 →
  Commercial owner / #ask-activation. Every other escalation contact: **TBC (10-G1)**.
- SLAs known: pre-vet 1–2 days, schemes 7–14 days. All other SLAs: **TBC (10-G3)**.
- DM leadership for escalations: **TBC (10-G2)**.

**Products overlay lane (bottom)**
Show which products add steps, as coloured markers on the stages they touch:
- Card acquiring (core path): Steps 1–11.
- Gateway only (MENAP): Step 1 flag → Step 8 MID inset → Step 11 test per MID.
- Payouts: Pay to Card, Pay to Bank: Step 3 quote → Step 4 questionnaires → Step 9.
- AFT: same as payouts.
- APMs, VAS, FX, Disputes: on the quote (Step 3); downstream steps **TBC**.
- Issuing: quote restriction noted (Step 3), questionnaires (Step 4); rest **TBC**.
- Platforms / PayFac / Marketplace / MoR: Step 4 Platform pre-screen + questionnaires;
  Step 7 Legal review auto-triggered for unlicensed PayFac; rest **TBC**.
- Crypto: Step 4 mandatory pre-vet + crypto questionnaires; rest **TBC**.
- Add an empty row "Other products: TBC — Onboarding Products to add".

**Validation stamps (purple)**
- Underwriting to validate: Stages 4, 6.
- Compliance / MLRO to validate: Stages 4, 6, 9, 11.
- Payouts & Schemes to validate: Stage 9 (and scheme registrations in Stage 4).
- Legal to validate: Stages 2, 7.
- SE & IE to add their steps: Stages 8, 11 (and any earlier integration work: TBC).

**Out of scope box (top-right)**
Upsell, downsell and churn (AM path); supplier NDAs (Procurement); post-handover
changes (MCRs, periodic reviews by AM).

**Open questions frame (bottom-right)** — list as yellow TBC stickies:
- Tier scope of full DM service (Tier 1 Gold vs Tier 1/2).
- Finance Go Live trigger rule.
- Germany NDA entity (SAS vs GmbH).
- Japan settlement currencies.
- Americas underwriter.
- Escalation contacts and SLAs per team.
- Compliance steps and owners.
- SE and IE steps.
- Downstream steps for APMs, VAS, Issuing, Crypto, Platforms.

---

## PART D: Full detail (every step, team and tool)

The full inventory is in `process-map/full-onboarding-process.md`. To build the detailed
board, paste each section from that file into Figma after this instruction:

> Add the following to the board. Use each row of the step tables as one process box in
> the lane of the "Who" team. Put the "Tools" entries as grey chips under the box and the
> "Output" as small text on the outgoing arrow. Keep every TBC as a yellow TBC tag.
> Follow the layout rules in Part A: no overlapping lines or objects, no cut-off or
> covered text. Keep BDR / Sales steps left of the DM entry gate.

Then, in order:
1. Section 1 (Team register) as a frame titled "Teams and roles", top of the board.
2. Section 2 (Tool register) as a frame titled "Tools and systems", next to it, grouped
   2a core systems, 2b AI agents, 2c policies and guides, 2d external data, 2e channels.
3. Sections 3 and 4 (matrices) as two table frames under the registers.
4. Section 5, one stage at a time, into the stage columns.
5. Section 6 as the "Open questions / to validate" frame, bottom-right.
