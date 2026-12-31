# REP / FLOW Focus + conversational AI (Cloudflare Worker)

This is the **full-stack** project, not a static-only ZIP. `public/` contains the existing v4 Focus workout app; `src/index.js` implements `POST /api/coach` and `GET /api/health` with a **Cloudflare Workers AI binding**. No OpenAI key required. Cloudflare Workers AI account access and usage/billing limits apply.

## Deployment

**Recommended for iPhone:** Upload the unzipped project files to a GitHub repository using Safari (preserve `public/` and `src/` paths), then in Cloudflare Workers & Pages create/import a Worker connected to that Git repository. Configure the build command as `npx wrangler deploy` if the integration asks for one, and the root as the repository root. Cloudflare UI options may differ. Do not use the static ZIP drag-and-drop uploader for this project; it can publish the HTML without the Worker script or AI binding.

**Computer alternative:** From the extracted root run `npx wrangler deploy` after Cloudflare login.

Do **not** paste this entire project into the Cloudflare code editor. If the AI binding is not applied by your deployment integration, add a Workers AI binding named `AI` in Worker Settings > Bindings and redeploy.

## Verify

Open `/api/health` on the newly deployed hostname. Expected JSON: `{"ok":true,"service":"repflow-ai","aiConfigured":true}`. Then open the Coach tab and send a message. GET `/api/coach` intentionally returns HTTP 405 JSON. If `/api/health` gives 404 or HTML, the Worker code did not deploy.

## Privacy / operations

Workout data remains in each browser's localStorage, not shared between devices. Recent workout context and chat messages are sent to Cloudflare Workers AI for answers. Do not enter sensitive health details. Public no-login AI endpoints can be abused and incur costs: before broadly sharing, configure Cloudflare rate limiting / bot protection / spending limits. This sample does not provide durable per-user rate limits or authentication. AI replies may be incorrect and are not medical advice. Keep a backup of existing workout data before switching domains or app versions.

Sources: https://developers.cloudflare.com/workers/static-assets/ ; https://developers.cloudflare.com/workers-ai/configuration/bindings/
