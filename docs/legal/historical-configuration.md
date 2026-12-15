# Historical legal configuration — kurstadttattoo.de

Migrated on 15 December 2026 from the shared legal template repository under [the migration ticket](https://github.com/digitalfreedom-co-za/kurstadttattoo.de/issues/82). Original source: [legal at `59e17cf`](https://github.com/digitalfreedom-co-za/legal/tree/59e17cf). The ticket retains the complete excerpts and source paths.

This record preserves the dates and unresolved points of the original evidence. It is not a new live-service or legal-compliance verification. Keep current website facts, decisions and generated texts in this repository; use `legal` only for general templates. Executed agreements and AVV/DPA PDFs belong in Paperless Business; keep only archive references here.

## Demo booking record — checked 18 November 2026

The source names RuW Lifestyle GmbH as the website's controller, with its seat and register details
in the site's imprint. The studio did not yet have its own Cal.com account. Test builds were prepared
with the developer account `marcelrgberger` and hidden event `marcelrgberger/kurstadttattoo-demo`,
titled “KurstadtTattoo Beratung (Demo)”, event ID `7890607`, duration 30 minutes. The event page
responded on that date. These details came from Decision Log #14, entry for #7 dated 12 November 2026.

Only explicit test builds with `PUBLIC_CAL_DEMO=true` embedded that demo calendar (#44). The source
recorded no `PUBLIC_CAL_LINK` repository variable and no demo flag in the deploy workflow. On
18 November the GitHub Pages preview at `/kurstadttattoo.de/termin/` loaded no Cal.com resources,
and its privacy text said no calendar was embedded. The domain had not yet switched to the new site.
These live/variable observations are historical and have not been repeated for this migration.

Demo bookings went to the developer account, not the studio, and did not create an appointment at the
studio. The demo privacy variant named Marcel R. G. Berger, while the central supplier record filed
the account under DigitalFreedom Global LLC. That recipient discrepancy was explicitly unresolved.
Privacy variants for no calendar, demo calendar and studio calendar existed in DE and EN (#44).

The Cal.com source recorded name, email, booking details, messages, IP and connection data when the
embed loads. It recorded a DPA binding on account creation, US processing with some sub-processors
elsewhere, DPF/UK Extension claims and Swiss SCCs (supplier privacy policy checked 6 October 2026).
These historical supplier assertions require verification against the applicable account agreement.

## Studio-calendar transition — retained checklist

The transition was assigned to [issue #38](https://github.com/digitalfreedom-co-za/kurstadttattoo.de/issues/38).
Before switching:

1. Verify the account belongs to RuW Lifestyle GmbH; record its name, creation date and applicable DPA evidence.
2. Recheck Cal.com's privacy policy and DPF listing, and record the date and applicable transfer basis.
3. Set `PUBLIC_CAL_LINK` to the studio event only as part of the authorised transition; check live and demo privacy/booking variants in DE and EN.
4. Raise `CONSENT_TEXT_VERSION` in `src/config/consent.ts` for the changed recipient.
5. Record that processing is then for the studio; decide separately whether the developer's demo event remains for local tests.

Resolve the demo-account recipient discrepancy before publishing the demo. This documentation change
does not execute the transition or establish that any checklist item is complete.

## Repository check — 15 December 2026

Read-only source inspection at `7ce76d98a918e4545234a3ec8acf2b634bd1fc3b`:

- [Deployment workflow](../../.github/workflows/deploy.yml) deploys on `main`; this documentation branch does not change it.
- [`src/config/booking.ts`](../../src/config/booking.ts) still gates the demo calendar behind `PUBLIC_CAL_DEMO=true` and selects the studio link from `PUBLIC_CAL_LINK`. Repository-variable values and the live site were not checked.
