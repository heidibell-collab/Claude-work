# Handover messages: DM process map (Heidi away for a week)

Two Slack messages:
1. For the SOP team (Joel, Mo, Daniel, Seb). Written for people with no context.
2. For Andre (Solutions Engineering), covering the SE part.

Fill in the [brackets] before posting.

---

## 1. SOP team (channel post)

Hi all, I'm off from [date] to [date], so here's everything you need to finish the Deal Management process map while I'm away. Nothing needs to come back to me before then.

*What this is*
• A process map of how a deal moves through Deal Management (DM): from the Salesforce account being set up, to the merchant being handed to Account Management after go-live
• It's for our new Head of Onboarding Products, so it needs to be crisp, accurate and easy to follow by someone new to Checkout
• Board: https://www.figma.com/board/X1MzhA1FxMcrUMcGBXj8hs/Onboarding-Process
• It's built from Adnan's 11 DM process docs. Anything those docs didn't confirm is marked *TBC*. Your job is to turn the TBCs into confirmed answers, in the same style as the rest of the map

*How the board works*
• Start on the *0 Overview* page. Each stage has its own page; use the Pages panel (left) to move between them
• Each row (lane) is a team. Black boxes are DM steps, coloured boxes are other teams, diamonds are decisions
• Under each box: who does it, then *Tools:*, then a blue *→* note saying what happens next (branches and loops are written here instead of extra arrows)
• At the bottom of every page there are four panels: Starts and ends · Teams and tools · Known gaps · *TBC / to validate*
• Commercial (BDR / Sales) works the deal alone in Stages 1a and 2. DM only comes in at the *DM entry gate*, when the opp reaches Propose / Trade or an NDA is signed. Stage 10 (chasing and escalations) runs across every stage after that

*What to do*
1. Reply in this thread with the stages you're taking, so nothing gets done twice. Suggested split is at the bottom, but swap if it suits you better
2. For each stage, work through the *TBC / to validate* panel and any "TBC" under a step
3. Get the answer from the team that owns it (listed below). Please don't fill a TBC from memory or a best guess. I've messaged each team with what we need and why, and told them their replies go to you. If a team hasn't replied after 3 working days, please chase them in the same thread
4. Confirmed answer → edit the text directly and add a FigJam comment saying who confirmed it, e.g. "Confirmed by [name], Underwriting, 12 Jan"
5. Not sure, or the team disagrees with a step → leave it as TBC and add a comment with what you found
6. Once a TBC is answered, delete it from the panel. Anything still open stays there

*Please keep it consistent*
• Step text: number + short action, e.g. "6.3 Initial review, KYB / KYC". Detail goes in the text under the box, not in the box
• Tools: name the actual system (Genesis, CAT, Ironclad, SF DSR…), not "the system"
• Plain British English, short phrases, no paragraphs
• *Don't move, resize or add boxes or arrows.* The layout is set up so lines never cross or overlap text, and moving one box breaks the whole page
• *New steps:* add a sticky note in the right lane, written as: step number · what happens · who · tools · what happens next. I'll rebuild the page when I'm back so the arrows stay clean
• The board is internal only: no merchant names, individuals' details or document contents

*What's TBC, and who to ask*
*Stage 2 – NDA* (Legal, DM leadership)
• Does DM review the NDA (2.4–2.9) before the DM entry gate, or only after it?
• Germany contracting entity: Checkout SAS or GmbH?
• Full list of approved oneNDA translations

*Stage 1b – DM deal intake* (DM leadership, Sales)
• DM pick-up SLA
• Full DM scope: Tier 1 Gold or Tier 1/2? The docs disagree, and this also affects Stage 9
• Sales manager escalation contact

*Stage 4 – Pre-vets* (Underwriting, Compliance, Schemes)
• Who does the scheme registrations, TPA and bank partner approvals the MCC risk list flags, and when
• Final mandatory pre-vet list (crypto regions, pharmacies, previously declined)
• Who the "onboarding team" in step 4.9 is

*Stage 5 – MAF* (Activation)
• Japan's supported settlement currencies

*Stage 6 – Underwriting* (Underwriting, Compliance / MLRO, Legal)
• Step 6.8 special approvals: the Compliance / MLRO steps, owners, systems and SLAs
• Underwriting first-review SLA
• Named Americas underwriter
• Regional UW lead escalation contacts

*Stage 7 – Contracts* (Legal, Legal Ops)
• Legal review SLA and escalation contact

*Stage 8 – Pricing Configuration* (Merchant Configuration, Financial Partnership)
• Merchant Configuration SLA and escalation contact
• Which system the breakglass MCR is raised in
• TPA SLAs and the MID application checklist (MENAP)
• SE steps: Andre is covering these separately

*Stage 9 – MLRO & Payouts* (Payouts, MLRO, Schemes)
• Payouts case system, and Payouts / MLRO SLAs
• Which tier DM raises the Payouts case for
• Scheme submission tooling

*Stage 10 – Escalations* (DM leadership, each team lead)
• An escalation contact per team and region
• Who counts as "DM leadership" and how to reach them
• SLAs for UW, Compliance, MLRO, Pricing, Legal, MC, Payouts
• What the chasing bots cover

*Stage 11 – Go-live* (SE, Integration Engineers, Finance, AM)
• Integration Engineers: the lane is empty and marked "To be added". Please find out which IE steps happen at go-live and add them as sticky notes
• Finance Go Live rule (USD 100k TPV in a month)
• SE steps beyond testing and monitoring: Andre is covering these

*Suggested split*
• [Joel]: Stages 2, 1b, 7
• [Mo]: Stages 4, 5, 6
• [Daniel]: Stages 8, 9
• [Seb]: Stages 10, 11 (including Integration Engineers)

*Done looks like*
• Every TBC is either answered (with a comment saying who confirmed it) or still marked TBC with a comment explaining why
• No boxes or arrows moved; any new steps are on sticky notes
• Please have it finished by *[date]*. While I'm away, questions go to [cover name]

Thank you all, this is a big help!

---

## 2. Andre (DM)

Hi Andre, I'm putting together the Deal Management process map for our new Head of Onboarding Products and need the Solutions Engineering part from you. Board: https://www.figma.com/board/X1MzhA1FxMcrUMcGBXj8hs/Onboarding-Process

These are the SE steps we have so far. Could you check them and fill in anything missing?

*Stage 8 – Pricing Configuration*
• 8.3: Sales, SE and Merchant Configuration agree what can be configured on a breakglass quote. Is that right? What else does SE do at this stage?

*Stage 11 – Go-live*
• 11.3: test transaction for each entity / MID with the merchant
• 11.4: merchant goes live
• 11.5: SE watches the first weeks for declines and integration issues; DM picks up anything for UW, Compliance or MC

*What I need*
• Any SE steps that are missing, especially before go-live (scoping, integration support)
• The tools SE uses at each step
• SE's escalation contact
• Who on the Integration Engineers side I should speak to, if you know

If it's easier, reply here with a list (step · what happens · who · tools · what happens next) and the SOP team will add it to the board. I'm away from [date], so ideally by [date]. Thank you!
