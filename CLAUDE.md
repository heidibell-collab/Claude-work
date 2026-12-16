# Claude-work — Commercial Operations, Checkout.com

Owner: Heidi Bell (heidi.bell@checkout.com), Commercial Operations.

## Merchant onboarding requirements sheets

When asked for **a requirements sheet for a merchant** (or "pending requirements",
"outstanding items", "what do we need to onboard X"), use the onboarding pack in this
repo — do not work from memory and do not re-read the Google Sheets unless asked to
refresh:

- `onboarding/requirements-matrix.json` — source of truth. Every requirement row, per
  contracting entity, with the acceptance criteria verbatim from the regional sheets,
  plus acceptable documents, alternatives and the commercial pack.
- `onboarding/REQUIREMENTS-PLAYBOOK.md` — how to assemble the sheet: what to ask, the
  five sections, the house rules, output formats.
- `onboarding/email-style.md` — how Heidi writes these requests. Follow it for any email
  or Slack draft.

Contracting entities covered: Checkout Ltd (UK), Checkout SAS (EEA), CKO UAE (acquiring),
CKO MENA (gateway only), CKO SG, CKO HK, CKO AU, CKO NZ, CKO JP, CKO USA, CKO Canada.

Rules of thumb:
- One full set of documents per contracting entity — they are underwritten separately.
- Always include the commercial pack (pricing, MSA / accession agreement, MAF link, MIDs)
  alongside the KYB/KYC/bank/credit rows; the regional sheets omit it but every real
  request includes it.
- Lead with long-lead items: certified ownership charts, audited financials, regulatory
  authorisations, notarised POAs.
- Flag what we can source ourselves (Companies House, KYCKR, ACRA, NZ registry, ORBIS,
  local commercial team) before asking the merchant for it.
- Label anything "subject to Compliance approval" as such. Never present a policy
  exception as standard.

The requirements content is classified **Internal**. Keep merchant names, individuals'
details and document contents out of anything shared outside Checkout.

## Refreshing the pack

The four regional sheets are linked in `sources` at the top of
`onboarding/requirements-matrix.json`. If policy changes, re-read them and rebuild the
JSON, then note the new `version` date.
