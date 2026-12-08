# AdMob app-ads.txt

ClubGamerZone publishes its authorized Google advertising seller record at:

```text
https://clubgamerzone.com/app-ads.txt
```

The source file is `public/app-ads.txt`. Vite copies it to the root of `dist/` during `npm run build`, and Netlify publishes it at the root of the production domain.

## Authorized seller record

```text
google.com, pub-3201044964854975, DIRECT, f08c47fec0942fa0
```

- `google.com` is the advertising system.
- `pub-3201044964854975` is the ClubGamerZone AdMob publisher ID supplied by the owner.
- `DIRECT` means ClubGamerZone directly controls that publisher account.
- `f08c47fec0942fa0` is Google's certification authority ID.

Do not alter the publisher ID or add another seller unless the owner confirms the record in AdMob. The developer website domain listed in Google Play and the App Store must remain `clubgamerzone.com` so the stores and AdMob resolve this exact root URL.

## Validation

Build locally and confirm the generated file:

```powershell
npm run build
Get-Content .\dist\app-ads.txt
```

After Netlify deploys the production branch, verify the public response:

```powershell
curl.exe -i https://clubgamerzone.com/app-ads.txt
```

The response must be HTTP `200`, use a plain-text content type, and contain the authorized seller record rather than the website HTML. AdMob may take at least 24 hours to crawl and update its status after a correct deployment.

## Status

- 2026-09-07 before implementation: the production URL returned the single-page application HTML because no static `app-ads.txt` existed.
- 2026-09-07 source implementation: commit `d755321` added the root file and documentation and was pushed to `origin/main`. The local production build and generated `dist/app-ads.txt` were verified.
- 2026-09-07 hosting status: Netlify reports that the free team's production deploys are paused because its deploy credits for the September 1–30 billing cycle are exhausted. The live custom-domain and Netlify fallback URLs therefore still return the previous single-page application HTML at `/app-ads.txt`. Production verification remains pending until deploy credits resume or the owner deliberately changes the Netlify plan.
- 2026-12-08 production resolution: commit `e62925d` removed protected intake configuration values from tracked documentation after Netlify's secret scanner blocked commit `5362ea6`. The following automatic deployment completed successfully. The custom-domain URL now returns HTTP `200`, `text/plain; charset=UTF-8`, and the exact authorized seller record. AdMob still controls its own recrawl schedule and may need at least 24 hours to update its status.
- No AdMob account settings, app-store listings, DNS records, email records, or advertising campaigns were changed.
