# ClubGamerZone project-inquiry delivery

## User flow

1. A visitor completes the bilingual project form and explicitly agrees to storage and follow-up.
2. The browser sends the form to `netlify/functions/inquiry.mjs` on the ClubGamerZone site.
3. The server validates required fields, length limits, the honeypot and form timing.
4. The server forwards the inquiry to SignalDesk using a protected shared token that is never sent to the browser.
5. SignalDesk resolves the `clubgamerzone` workspace and `ClubGamerZone website` product, then creates a `new_inquiry` lead.
6. The visitor sees a confirmation and may optionally continue with the same details in WhatsApp.

## Protected Netlify configuration

Configure these values only in the ClubGamerZone Netlify environment:

- `SIGNALDESK_INTAKE_URL`: the private SignalDesk ingestion endpoint configured in Netlify; never place its value in Git.
- `SIGNALDESK_INTAKE_TOKEN`: the shared server-only authentication token configured in Netlify; never place its value in Git.

The SignalDesk environment requires the same `SIGNALDESK_INTAKE_TOKEN`, plus its existing `SUPABASE_URL` and a server-only `SUPABASE_SERVICE_ROLE_KEY`.

Never add these secret values to Git, browser variables, screenshots, ordinary CRM records or this document.

## Production activation status

- September 3, 2026: both Netlify projects were configured with their required protected variables, and the Supabase lead-details migration was applied and verified.
- September 3, 2026: the form implementation was pushed to GitHub in commit `35aada3`.
- Netlify skipped the production deploy because the team had exhausted its available deploy credits for the billing cycle. The dashboard shows the current free-plan cycle as September 1-30 and the remaining operational credits expiring September 30. The published site therefore remains on `fff80a3` and still uses the previous form until deploys resume.
- The same source was also published as private version 8 of the existing ClubGamerZone Sites deployment for owner review. That private deployment does not replace `clubgamerzone.com` or Netlify's production function configuration.
- After credits reset or the team is upgraded, publish `35aada3` or a later commit and run one clearly labeled consented test inquiry before treating the integration as production-ready.

## Captured attribution

The form records name, email, optional phone, project type, project description, language, page URL and the `utm_source`, `utm_medium` and `utm_campaign` query parameters. The initial source is `Website form` and the CRM stage is `new_inquiry`.

## Privacy behavior

The consent checkbox is required. WhatsApp is optional after the CRM confirms receipt. The privacy policy explains both transfers. The server does not log the visitor's submitted fields.
