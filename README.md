# Offrix

Play Store review tasks. A static page (`index.html`, hosted on Vercel); the API and the admin live in
mapp (`mystery-backend-api`: `app/offrix`, dashboard at https://mapp.meapps.xyz/offrix).

Task link (copy it from mapp → Offrix Reviews → Campaigns):

    https://<offrix domain>/?c=<campaignId>&pub=<publisher code>

The app adds its user id: PiggyReward appends `&sub_aff_id=<uid>&aff_sub1=<taskId>&aff_sub2=9&googleaid=<gaid>`
to every task link. The user copies the review, posts it on the Play Store and uploads a screenshot. OCR approves it
when it finds the review text, otherwise it waits in mapp for review. On approval mapp calls the publisher's postback URL.

The page calls `/api/*` on its own domain; `vercel.json` rewrites that to `https://mapp.meapps.xyz/api/v1/offrix/*`,
so users never see mapp. `?api=` overrides the API base for local testing.

The old Express offerwall (server.js, admin.html) is in git history before this change.

## Coolify / any server

`Dockerfile` + `nginx.conf` serve the page on port 80 and forward `/api/*` to mapp (the same thing `vercel.json`
does on Vercel). In Coolify: build pack **Dockerfile**, Ports Exposes **80**, domain `https://offrix.meapps.xyz`.
