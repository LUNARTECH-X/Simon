# Source patches

Durable, source-level patches that survive a Postiz rebuild. Drop these into a fresh clone of Postiz and run `pnpm run build` — the patches will be baked into the build output.

## Files

| File | Replaces | Purpose |
|---|---|---|
| `use.media.directory.ts` | `libraries/react-shared-libraries/src/helpers/use.media.directory.ts` | Hook now swaps `.pdf` URLs → `_thumb.jpg` URLs for image rendering |
| `media.component.tsx` | `apps/frontend/src/components/media/media.component.tsx` | (1) `application/pdf` in default allowedFileTypes, (2) flex-column tile layout with filename row below image |
| `editor.tsx` | `apps/frontend/src/components/new-launch/editor.tsx` | `application/pdf` in post composer's allowedFileTypes |

## What's NOT here (and why)

Several patches we applied live in **compiled JavaScript** because they're inside the `dist/` folder that gets regenerated on every backend build. For each, the equivalent source change is described in the relevant doc:

| Compiled-JS patch | Source-level equivalent (described in) |
|---|---|
| LinkedIn scopes — drop org scopes | `docs/02-linkedin-integration.md` Trap 3 |
| LinkedIn `prompt=none` removal | `docs/02-linkedin-integration.md` Trap 4 |
| LinkedIn single-shot PUT for PDFs | `docs/02-linkedin-integration.md` Trap 5 |
| LinkedIn `isPdf` auto-detect | `docs/02-linkedin-integration.md` Trap 6 |
| Sharp skip for PDFs | `docs/02-linkedin-integration.md` Trap 7 |
| PDF in MIME allowlists (4 places) | `docs/03-pdf-support.md` Layer 2 + 3 |
| PDF in `ValidUrlExtension` | `docs/03-pdf-support.md` Layer 4 |
| Thumbnail generation hook in `media.controller.ts` | `docs/04-thumbnail-generation.md` |
| `getMaxSize` PDF branch | `docs/03-pdf-support.md` Layer 2 |

A `git diff` against upstream after applying all the documented patches is the proper "patch set." This folder captures the three patches you can copy verbatim.

## How to apply

```bash
# Fresh clone of Postiz
git clone https://github.com/gitroomhq/postiz-app
cd postiz-app

# Drop in the durable patches
cp /path/to/Simon/docs/patches/use.media.directory.ts libraries/react-shared-libraries/src/helpers/
cp /path/to/Simon/docs/patches/media.component.tsx apps/frontend/src/components/media/
cp /path/to/Simon/docs/patches/editor.tsx apps/frontend/src/components/new-launch/

# Apply the other (TS file) changes manually per the docs
# Then build
pnpm install
pnpm run build
```

The compiled-JS hot-patches in the docs are useful for **debugging without rebuilding**. They're wiped by `pnpm build`, but you can apply them inside the running container with `docker exec` for fast iteration.
