# Messages to every team we need to check with: DM process map

One Slack message per team, each saying what we need and why. Fill in the [brackets] before
sending. Replies go to the SOP team (Joel, Mo, Daniel, Seb) while Heidi is away; they update
the board.

Board: https://www.figma.com/board/X1MzhA1FxMcrUMcGBXj8hs/Onboarding-Process

## Who we need to check with

| # | Team | Stages | Why we need them |
|---|---|---|---|
| 1 | DM leadership | 1b, 2, 4, 9, 10 | Two answers decide how the whole map reads: when DM joins a deal and which tier gets full DM |
| 2 | Sales / Commercial (incl. BDR, Partnerships, Commercial Director) | 1a, 1b, 2, 11 | Commercial runs the deal alone until the DM entry gate; Sales must confirm the trigger and its own steps |
| 3 | Legal + Legal Operations | 2, 3, 7 | The NDA playbook and the DM process contradict each other on who handles red flags |
| 4 | Pricing (Pricing team, margin approvers, Strategic Pricing, Pricing Product, Billing) | 3, 5 | Quote approval gates the MAF; there's no SLA, so DM can't give the merchant a date |
| 5 | Underwriting | 4, 5, 6, 9 | Biggest stage on the map, built from the DM side only; SLAs and contacts are missing |
| 6 | Compliance / Commercial Compliance / MLRO | 4, 6, 9, 11 | We know when they're involved but not what they do or how long it takes |
| 7 | Payouts + Schemes | 4, 9 | Payouts deals add 7–14 days for schemes alone; the system and SLAs are unknown |
| 8 | Activation | 5 | A wrong settlement currency blocks the MAF and forces a new opp + quote |
| 9 | Merchant Configuration | 1, 5, 8, 9, 11 | Last step before go-live; without an SLA we can't commit a go-live date |
| 10 | Solutions Engineers (Andre) | 8, 11 | Manager asked for SE in the map; we only have three SE steps |
| 11 | Integration Engineers | 8, 11 | Not in any source doc; the lane is empty |
| 12 | Financial Partnership (MENAP) | 8 | Gateway-only deals can't go live without the MID, and this track is the least documented |
| 13 | Finance | 11 | Owner of the "Finance Go Live" rule is unknown |
| 14 | Account Management | 4, 9, 11 | The handoff is the end of the map; AM should confirm what they need to receive |
| 15 | Product + Marketing | 7 | They sign off contract clauses; we need the contact and turnaround |
| 16 | Salesforce support | 1 | They fix alias errors at intake; we need the route and turnaround |

Not messaged: the Head of Onboarding Products is the audience, but the downstream product
steps (APMs, VAS, FX, disputes, Issuing, crypto, platforms) are a gap for them to fill later.

---

## 1. DM leadership — [name]

Hi [name], we're building a process map of the full DM deal flow, from SF account to AM handoff, for our new Head of Onboarding Products. It's built from Adnan's 11 DM docs, and a few answers can only come from DM leadership. Each one changes how the map reads, so these are the most important on the board.

• *When does DM join the NDA?* The map shows DM coming in at the entry gate (opp at Propose / Trade, or NDA signed). But the NDA doc has DM reviewing the merchant's NDA (steps 2.4–2.9), which would mean DM is in before the gate. Which is right?
• *Full DM scope:* Tier 1 Gold only, or Tier 1/2? The docs disagree. It decides which deals get full DM, and which deals DM raises the Payouts case for (Stage 9).
• *Pick-up SLA:* how quickly should DM pick up a deal once Sales loops us in (Stage 1b)?
• *Escalation:* who counts as "DM leadership" for escalations, and how should DM reach them (Stage 10)? Today the escalation route on the map ends in TBC.
• *"Onboarding team":* who receives the questionnaire link in step 4.9?
• *Deal tracker:* is one planned? There's no single place for open items today (10-G4).

Could you reply in this thread by *[date]*? I'm away from [date], so [SOP name] will pick up your answers and update the board.

---

## 2. Sales / Commercial — [Sales leadership name]

Hi [name], we're mapping the full deal flow for our new Head of Onboarding Products, so they can see who does what from first lead to AM handoff. The Commercial steps came from DM's docs, so we'd like Sales to confirm they match how you actually work.

*Please check*
• *Stage 1a:*
  • BDR converts the lead and creates the account
  • Sales runs Discover / Explore
  • One account + opportunity per legal entity
  • Partnerships are told if the deal is partner-sourced
• *The DM entry gate:* DM joins when the opp reaches Propose / Trade, or when an NDA is signed. Is that the right trigger?
• *Stage 11:* Sales owns the account for 3 months after go-live, then hands it to AM. Is that still right?

*Please tell us*
• Escalation contacts: Sales manager, BDR and Partnerships. These are blank on the map today
• Commercial Director: do they still risk-accept minor NDA red flags (2.7)? Where is that approval recorded? Today it isn't (2-G5)

Why it matters: this is the start of every deal. If the trigger for DM joining is wrong, the rest of the map is out of step.

Could you reply in this thread by *[date]*? While I'm away, [SOP name] will update the board.

---

## 3. Legal + Legal Operations — [name]

Hi [name], we're mapping the DM deal flow for our new Head of Onboarding Products. Legal appears at three points: the NDA, the wording on breakglass quotes, and the contract redlines. We need you to confirm a few things, because the NDA playbook and the DM process currently say different things.

• *NDA red flags (2-G1):* the playbook says escalate to Legal, but DM's process has the Commercial Director risk-accepting minor flags. Which is current?
• *Red-flag definition (2-G2):* is there a written definition of a minor vs a major red flag?
• *Germany (2-G3):* is the contracting entity Checkout SAS or Checkout GmbH?
• *oneNDA translations:* where can we find the full list of approved translations?
• *Contracts (7.5):* what's the SLA for reviewing CSA redlines, and who is the escalation contact?
• *Legal Ops (7-G2):* Ironclad only allows two CCs and no extra reviewers. Is there a fix or a workaround?

Why it matters: the map will be the base for our SOPs. If it shows the wrong escalation route, DM will keep following it.

Could you reply in this thread by *[date]*? While I'm away, [SOP name] will update the board.

---

## 4. Pricing — [Pricing team / Strategic Pricing contacts]

Hi [name], we're mapping the DM deal flow for our new Head of Onboarding Products. Quote approval is one of the longest waits before we can send the MAF, so we want the Pricing steps to be right.

*Please check (Stage 3)*
• *3.7 approvals:* Tier 1 Gold quotes go to the Pricing team; all others go to margin approvers; feedback comes on Slack
• *Breakglass complexity levels (3B.4):*
  1. Cosmetic
  2. Standard terms
  3. Bespoke / legal
  4. Global quote (more than 3 entities)
  5. Separate billing per entity
  Is that right, and which teams need to join at each level?
• *Re-raised MAF (Stage 5):* Strategic Pricing approves and pushes the new quote

*Please tell us*
• Approval SLAs for the Pricing team, margin approvers and Strategic Pricing
• Escalation contacts for each
• Billing: who approves separate MMB billing per legal entity?

Why it matters: without an SLA, DM can't give the merchant a date for the quote, and the MAF can't go out until the quote is approved.

Could you reply in this thread by *[date]*? While I'm away, [SOP name] will update the board.

---

## 5. Underwriting — Dean, Jamshed, Nassim (+ Americas: [name])

Hi all, we're mapping the DM deal flow for our new Head of Onboarding Products. Underwriting is the biggest stage on the map, and it's the one merchants feel most. We built it from DM's side only, so we need you to confirm it.

*Please check*
• *4.6 pre-vet outcome:* positive, neutral or negative, with a 1–2 day SLA
• *5.8:* the case is created and an underwriter assigned in Genesis or the RA tool
• *6.1–6.9:*
  • Pick-up and initial KYB / KYC review
  • Asks go back via DM
  • Special approvals
  • Decision: reserves are set by UW only
• *9.5:* UW passes the payouts pack to Payouts with the MAF (new merchants)

*Please tell us*
• SLAs for first review and for replies once the merchant responds
• Regional UW lead escalation contacts
• The named Americas underwriter (the docs conflict)
• The final mandatory pre-vet list: crypto regions, pharmacies, previously declined
• Who owns the regional checklists? They're not compliance-approved today (6-G3)

Why it matters: DM uses these SLAs to set the merchant's expectations, and the contacts are how DM escalates. Right now both are blank on the map.

Could you reply in this thread by *[date]*? While I'm away, [SOP name] will update the board.

---

## 6. Compliance / Commercial Compliance / MLRO — [name]

Hi [name], we're mapping the DM deal flow for our new Head of Onboarding Products. Your steps are the thinnest on the map: we know when Compliance and MLRO get involved, but not what happens or how long it takes. Could you fill that in?

• *6.8 special approvals* (high-risk merchants, PEPs, policy exceptions): what are the steps, and who owns them? Which system is used, and what's the SLA?
• *Commercial Compliance:* when should DM bring you in early?
• *9.7 MLRO approval for payouts / AFT:* what are the steps, system and SLA? The UW analyst applies for new merchants and Payouts for existing ones. Is that right?
• *Stage 4:* the MCC risk list flags AML and the AFT mandate. Does Compliance act on these at pre-vet stage, or later?
• *Stage 11:* periodic reviews (e.g. quarterly). Who sets them up, and when?
• Escalation contacts

Why it matters: the Head of Onboarding Products needs to see where approvals sit, because they're often what moves the go-live date.

Could you reply in this thread by *[date]*? While I'm away, [SOP name] will update the board.

---

## 7. Payouts + Schemes — [name]

Hi [name], we're mapping the DM deal flow for our new Head of Onboarding Products. On payouts deals (PTC, PTB, AFT), the scheme step alone adds 7–14 days, so we want the path to be accurate.

*Please check (Stage 9)*
• *9.1–9.4:* DM confirms payouts are in scope, sends the payouts pack and checks it's complete
• *9.5:* UW passes the pack to you (new merchants), or AM raises a Payouts case (existing merchants)
• *9.6–9.8:* Payouts review, then MLRO approval, then scheme submission (Visa, Mastercard), repeated until approved
• *9.9:* you confirm approval to Sales, then Merchant Configuration sets up payouts

*Please tell us*
• What system is the "Payouts case" raised in?
• What are the SLAs for Payouts review and for MLRO approval?
• What tool is used for scheme submission?
• *Stage 4:* who does the scheme registrations the MCC risk list flags, and at what point?
• Could DM be copied on scheme feedback (4-G8)? Today DM often misses it
• Escalation contact

Why it matters: DM gives the merchant a go-live date. Without the real Payouts path and SLAs, that date is a guess.

Could you reply in this thread by *[date]*? While I'm away, [SOP name] will update the board.

---

## 8. Activation — #ask-activation

Hi team, we're mapping the DM deal flow for our new Head of Onboarding Products and have a few MAF questions for Stage 5:

• Which settlement currencies are supported for *Japan*?
• *MAF delivery:* the legacy link goes to UK / EEA merchants, and the dashboard invite to US, Canada, Brazil and standalone. Is that still the split?
• Is it still true that a dashboard invite can't be resent (5-G5)?
• Is #ask-activation the right route when a merchant hasn't received the MAF? Who's the escalation contact?

Why it matters: a wrong settlement currency blocks the MAF. DM then has to terminate it and start again with a new opp and quote, so we want the rules on the map to be right.

Could you reply in the thread by *[date]*? While I'm away, [SOP name] will update the board.

---

## 9. Merchant Configuration — [name]

Hi [name], we're mapping the DM deal flow for our new Head of Onboarding Products. Merchant Configuration is the last step before go-live, so we need your part to be accurate.

*Please check*
• *8.5:* configure, set live and share the entity ID. Standard quotes come through automatically from Quote to Cash; breakglass quotes need a manual MCR
• *8M.7:* record the MID and billing / rev-share for MENAP gateway-only deals
• *9.9:* set up payouts from the quote pricing
• *11.1:* the entity is live in CAT
• *1.9 and 5.9:* you fix client / entity ID errors when DM finds them

*Please tell us*
• What system is the breakglass MCR raised in?
• What's the SLA from MCR to entity live?
• Could DM get a "config complete" notification (8-G2)? Today DM has to check
• Escalation contact

Why it matters: without your SLA, DM can't commit to a go-live date with the merchant.

Could you reply in this thread by *[date]*? While I'm away, [SOP name] will update the board.

---

## 10. Solutions Engineers — Andre

Hi Andre, we're mapping the DM deal flow for our new Head of Onboarding Products, and we've been asked to include the SE part properly. At the moment we only have three SE steps, all from DM's docs:

• *8.3:* Sales, SE and Merchant Configuration agree what a breakglass quote can configure
• *11.3–11.4:* a test transaction for each entity / MID with the merchant, then go-live
• *11.5:* SE watches the first weeks for declines and integration issues. DM takes back anything for UW, Compliance or MC

*Please tell us*
• Is the above right?
• What's missing? When does SE first join a deal, and does SE do scoping or integration support before go-live?
• What tools does SE use at each step?
• Who is SE's escalation contact?
• Who should we speak to on the Integration Engineers side?

Why it matters: at the moment the map makes it look like SE only appears at the very end, which probably isn't true.

If it's easier, reply with a list (step · what happens · who · tools · what happens next) by *[date]*. While I'm away, [SOP name] will add it to the board.

---

## 11. Integration Engineers — [IE lead]

Hi [name], we're mapping the DM deal flow for our new Head of Onboarding Products. Integration Engineers aren't in any of our source docs, so your lane on the map is empty and marked "To be added". We'd really like your input to fill it in.

• When do IE join a deal, and what triggers it?
• What are your steps, from first contact to go-live? If it's easier, send them as a list: step · what happens · who · tools · what happens next
• How do you hand work to and from SE, and to and from Merchant Configuration?
• What tools do you use?
• Who is your escalation contact?

Why it matters: without IE, the map shows a gap between configuration and go-live, and our manager has asked for IE to be included.

Could you reply in this thread by *[date]*? While I'm away, [SOP name] will update the board.

---

## 12. Financial Partnership (MENAP) — [name]

Hi [name], we're mapping the DM deal flow for our new Head of Onboarding Products. It includes the MENAP gateway-only MID track (Stage 8), which is the least documented part of the map.

*Please check (8M.1–8M.7)*
• *8M.1:* DM checks whether Checkout is in the flow of funds. If not, the deal is gateway-only
• *8M.2:* you confirm the country, entity, TPA and MID type (CYBS, MPGS and / or NPG for Saudi Arabia)
• *8M.3:* DM and you agree who applies. The merchant must already hold a bank account with the TPA
• *8M.4–8M.6:* you provide the application package, DM submits and tracks it, and the TPA issues the MID to the MENA DM mailbox

*Please tell us*
• Is there an MID application checklist we can link to (8-G3)?
• What are the SLAs for each TPA?
• Who is your escalation contact?

Why it matters: a gateway-only deal can't go live without the MID. The MID is also the step that most often surprises merchants on timing.

Could you reply in this thread by *[date]*? While I'm away, [SOP name] will update the board.

---

## 13. Finance — [name]

Hi [name], quick one for the DM process map we're building for our new Head of Onboarding Products. At go-live (11.4) we note the "Finance Go Live" rule: USD 100k TPV in a month, recorded on the opportunity.

• Is that the current rule, and who owns it?
• Is it set automatically, or does someone update the opportunity?

Why it matters: it defines when a deal counts as live, so the end of the map needs to match it.

Could you reply by *[date]*? While I'm away, [SOP name] will update the board.

---

## 14. Account Management — [name]

Hi [name], we're mapping the DM deal flow for our new Head of Onboarding Products. It ends with the handoff to AM, so we'd like AM to confirm that end is right.

• *11.6–11.8:* Sales owns the account for 3 months after go-live. Before handing it to AM, Sales briefs AM on the live scope, open conditions and ongoing reviews. DM isn't part of the handoff. Is that right?
• What does AM need to receive at handover?
• *Stage 9:* for existing merchants, AM raises the Payouts case. Is that still right?
• *Stage 1:* for cross-sell on managed accounts, AM creates the opportunity. Is that right?
• Escalation contact

Why it matters: the handoff is the finish line for the whole process. If AM needs something we don't hand over today, the map is where to show it.

Could you reply by *[date]*? While I'm away, [SOP name] will update the board.

---

## 15. Product + Marketing — [names]

Hi both, quick one for the DM process map we're building for our new Head of Onboarding Products. During contracts (7.3), DM loops in Product on product clauses and Marketing on the marketing clause.

• Who should DM contact, and in which channel?
• What's the usual turnaround?

Why it matters: these sign-offs sit on the contract's path to signature, so they need a named contact on the map.

Could you reply by *[date]*? While I'm away, [SOP name] will update the board.

---

## 16. Salesforce support — salesforce.support mailbox

Hi team, quick one for the DM process map. At deal intake (1.9), DM sends CKO Merchant Name / Alias errors to the salesforce.support mailbox.

• Is that still the right route, and what's the usual turnaround?
• Is any Salesforce ↔ CAT back-sync planned (1-G3)? Today, fixes have to be made in both places.

Why it matters: intake errors that aren't fixed early carry through to the MAF and configuration.

Thank you!
