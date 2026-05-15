# Source patches

Durable, source-level patches that survive a Postiz rebuild. Drop these into a fresh clone of Postiz and run `pnpm run build` — the patches will be baked into the build output.

## Files

| File | Replaces | Purpose |
|---|---|---|
| `use.media.directory.ts` | `libraries/react-shared-libraries/src/helpers/use.media.directory.ts` | Hook swaps `.pdf` URLs → `_thumb.jpg` URLs so `<img>` tags display thumbnails for PDFs everywhere automatically |
| `media.component.tsx` | `apps/frontend/src/components/media/media.component.tsx` | (1) `application/pdf` in default `allowedFileTypes`; (2) flex-column tile layout with filename label below image (vs. broken absolute-overlay) |
| `editor.tsx` | `apps/frontend/src/components/new-launch/editor.tsx` | `application/pdf` in the post composer's `allowedFileTypes` |
| `linkedin.provider.tsx` | `apps/frontend/src/components/new-launch/providers/linkedin/linkedin.provider.tsx` | Reverted to the upstream form. Document title now handled globally in `manage.modal.tsx` instead of per-channel |
| `manage.modal.tsx` | `apps/frontend/src/components/new-launch/manage.modal.tsx` | **NEW UX**: a single global "Document title (required for PDF posts)" input that auto-appears above the editor when a PDF is attached. One title applies to every selected channel at submit time |
| `store.ts` | `apps/frontend/src/components/new-launch/store.ts` | Adds `pdfDocumentTitle: string` + `setPdfDocumentTitle(...)` to the launch store — the single source of truth used by both UI input and submit-time injection |
| `media.dto.ts` | `libraries/nestjs-libraries/src/dtos/media/media.dto.ts` | `@IsUrl()` → `@IsUrl({ require_tld: false })` on `thumbnail` field. Required because PDF thumbnails are served from `http://localhost:4007/...` which has no TLD — default validator rejected the URL and blocked the entire post submission |
| `calendar.tsx` | `apps/frontend/src/components/launches/calendar.tsx` | Adds the **in-tile progress bar** (2px purple sweep while `state === 'QUEUE'`) and a **green flash** (1.8s pulse on the QUEUE→PUBLISHED transition) via `useRef`+`useEffect` |
| `calendar.context.tsx` | `apps/frontend/src/components/launches/calendar.context.tsx` | Conditional SWR `refreshInterval`: 2.5s when any post is QUEUE, 1 hour otherwise. Applied to both calendar + list views |
| `global.scss` | `apps/frontend/src/app/global.scss` | `@keyframes postizProgressSweep` + `@keyframes postizPublishedPulse` — the two CSS animations used by the in-tile progress UI |

## Compiled-JS hot-patches (described in docs, applied via `docker exec`)

These live inside `dist/` and get wiped on every backend build. Equivalent source changes are listed below — for each, the doc explains the exact diff to apply.

| Compiled-JS patch | Where to apply in source | Doc reference |
|---|---|---|
| LinkedIn scopes — drop org scopes you can't get approved for | `libraries/nestjs-libraries/src/integrations/social/linkedin.provider.ts` | `docs/02-linkedin-integration.md` Trap 3 |
| LinkedIn `prompt=none` removal | same file, `generateAuthUrl()` | `docs/02-linkedin-integration.md` Trap 4 |
| LinkedIn single-shot PUT for PDFs (the chunked-PUT bug) | same file, `uploadPicture()` | `docs/02-linkedin-integration.md` Trap 5 |
| LinkedIn `isPdf` auto-detect in `post()` | same file | `docs/02-linkedin-integration.md` Trap 6 |
| Skip Sharp for PDFs in `prepareMediaBuffer` | same file | `docs/02-linkedin-integration.md` Trap 7 |
| `application/pdf` in MIME allowlists (4 places: `local.storage.ts`, `cloudflare.storage.ts`, `custom.upload.validation.ts`, `public.integrations.controller.ts`) | each respective file | `docs/03-pdf-support.md` Layers 2 + 3 |
| `.pdf` extension in `ValidUrlExtension` | `libraries/helpers/src/utils/valid.url.path.ts` | `docs/03-pdf-support.md` Layer 4 |
| PDF thumbnail generation hook in `media.controller.ts` | `apps/backend/src/api/routes/media.controller.ts` | `docs/04-thumbnail-generation.md` |
| `getMaxSize` PDF branch in custom validation pipe | `libraries/nestjs-libraries/src/upload/custom.upload.validation.ts` | `docs/03-pdf-support.md` Layer 2 |

## How to apply

```bash
# Fresh clone of Postiz
git clone https://github.com/gitroomhq/postiz-app
cd postiz-app

# Drop in the durable .ts/.tsx patches verbatim
cp /path/to/Simon/docs/patches/use.media.directory.ts libraries/react-shared-libraries/src/helpers/
cp /path/to/Simon/docs/patches/media.component.tsx     apps/frontend/src/components/media/
cp /path/to/Simon/docs/patches/editor.tsx              apps/frontend/src/components/new-launch/
cp /path/to/Simon/docs/patches/linkedin.provider.tsx   apps/frontend/src/components/new-launch/providers/linkedin/
cp /path/to/Simon/docs/patches/manage.modal.tsx        apps/frontend/src/components/new-launch/
cp /path/to/Simon/docs/patches/store.ts                apps/frontend/src/components/new-launch/
cp /path/to/Simon/docs/patches/media.dto.ts            libraries/nestjs-libraries/src/dtos/media/

# Apply the compiled-JS-equivalent changes to the .ts files per the docs
# (see the table above for which files + which doc)

pnpm install
pnpm run build

# Install poppler-utils for PDF thumbnail generation
docker exec postiz apt-get update && docker exec postiz apt-get install -y poppler-utils
```

The compiled-JS hot-patches are useful for **debugging without rebuilding** — apply them inside the running container with `docker exec` + `sed`/Python for fast iteration. They die on `pnpm build`, so once a change is stable, port it to the .ts file in `docs/patches/` and re-build.
