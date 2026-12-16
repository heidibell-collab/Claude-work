# Merchant requirements sheet — playbook

Classification: Internal. Source of truth: `requirements-matrix.json` in this folder,
built from the four regional onboarding requirements sheets (links at the top of the JSON).

When Heidi asks for "a requirements sheet for [merchant]", produce the full set below.
Do not ask a long list of questions first — build the sheet from what is known, mark
assumptions, and flag only the gaps that change the answer.

## 1. Intake — what determines the contents

| Input | Why it matters |
|---|---|
| Contracting entity / entities | The whole matrix keys off this. One sheet (or tab) per contracting entity — each is underwritten separately and needs a full set of documents. |
| Acquiring or gateway-only | CKO MENA gateway needs TPA MID details instead of a settlement bank account, and no processing statements, financials, directors or UBO docs. |
| Expected annual PV (USD) | > USD 25m triggers audited financials. |
| Total exposure (USD) | > USD 300k triggers audited financials. APAC: under USD 1.5m on a non-high-risk MCC = no financials, mandatory reserves instead. |
| MCC / business model | High credit risk triggers financials regardless of size. Check the MAC for processing statement requirements (3, 6 or 12 months). |
| Ownership structure | Complex structure triggers the chart in APAC / CKO UAE. UK, EEA and Canada effectively always need it. |
| Signatory is a director? | Non-director signatory triggers POA / board resolution / letter of authority. |
| Publicly listed? | US listed companies: no KYC docs, no UBO/control person. UK/EEA listed: control person identified only, not verified. |
| ESR requested? | Settlement to a sister/parent account or out of jurisdiction needs written confirmation from the authorised signatory if they did not submit the MAF. |
| EDD triggered? | APAC: adds ID and address documents for one non-signatory director. |
| Regulated business? | Adds the regulatory licence, AML/CTF questionnaire and the merchant's AML/KYC policy. |

## 2. Structure of the sheet

Always these five sections, in this order, with "not required" rows kept visible so
the merchant can see the full picture:

1. **KYB** — proof of existence / company extract, ownership structure chart, M&AA or
   constitution, tax registration (MENA), entity proof of address
2. **KYC** — authorised signatory (director), authorised signatory (non-director /
   non-UBO), directors, UBOs / control person, IDV facial verification (SG)
3. **Bank validation** — settlement bank account, or TPA MID details for gateway
4. **Credit review** — commercial figures, processing statements, audited financials
5. **Other** — Japan 3DS questionnaire, and anything merchant-specific

Then a **commercial pack** block (pricing schedule, MSA / accession agreement, MAF link,
MIDs, AML/CTF questionnaire, regulatory licence, business plan) — see `commercial_pack`
in the JSON. These are not in the regional sheets but appear in every real requirements
email, so include them.

For each row give: what is required, the acceptance criteria (dating, colour, signed by
whom), and where it can be sourced internally (Companies House, KYCKR, ACRA, NZ registry,
ORBIS, or purchased by the local commercial team) so we don't ask the merchant for
something we can pull ourselves.

## 3. House rules that apply to every sheet

- **One full set per contracting entity.** Never merge two entities into one list.
- **Pre-fill what we already hold** and mark it clearly (Heidi uses red text in the
  spreadsheet for pre-filled rows) so the merchant only fills the blanks.
- **Call out long-lead items first** — certified ownership charts, audited financials,
  regulatory authorisations and notarised POAs take the longest. Say so explicitly.
- **Internal sources before merchant asks.** Flag anything we can buy or download.
- **Acceptable documents and alternatives** go with the sheet, not in a separate
  conversation — see `acceptable_documents` in the JSON. Anything marked "subject to
  Compliance approval" must be labelled as such.
- **Blocking issues.** For CKO SAS, failure to identify a UBO or controlling person
  blocks onboarding and goes to SAS Compliance. Japan's 3DS questionnaire has no
  alternative. Say this plainly rather than listing it as an ordinary row.
- **Dating.** Ownership charts within 12 months; EEA company extracts within 3 months;
  bank documents within 12 months; proof of address within 3 months (6 for Japan).
- **MAF route.** ID documents coming through the MAF are auto-validated via Onfido;
  anything added afterwards needs Onfido screening in Genesis with the integrated check.

## 4. Output formats

Produce whichever is asked for; default to the first two together.

1. **Spreadsheet** — one tab per contracting entity, columns: Section | Requirement |
   What we need | Acceptable documents | Status (Outstanding / Received / Pre-filled) |
   Owner | Notes. Pre-filled rows in red.
2. **Email** — Heidi's house style, see `email-style.md`.
3. **Checklist** — flat bullet list grouped by section, for Slack or a Genesis case note.

## 5. Things the regional sheets do not cover but real requests always do

- MIDs per acquirer for gateway applications (e.g. MPGS, NPG, CYBS, Tabby, Amex, SAAB)
- KSA: VAT certificate and National Address Certificate (building number, address line 1
  in Arabic, district in Arabic, city in Arabic — email is acceptable if no certificate)
- Confirmation of whether an accession agreement will be signed
- Consumer-lending merchants: written confirmation that we only process repayments of the
  entity's own loans, no payday or sub-60-day loans, and no surcharge on card repayments
