# 07 — Document posts UX (PDFs on LinkedIn)

Notes on the user-facing flow we built for posting PDFs to LinkedIn as native document carousels.

## The end goal

A user uploads a PDF, attaches it to a post, types a caption, picks one or more LinkedIn channels (personal feed and/or a Company Page), gives it a title, hits Submit. The PDF appears on every selected channel as a swipeable document carousel with the title shown above it. No fiddling with per-channel settings, no defaulting to "slides", no surprise validation errors.

## What was broken out of the box

| Layer | Broken behavior | Fix |
|---|---|---|
| Media picker | Rejected `application/pdf` in the file-type validator | See `docs/03-pdf-support.md` |
| Upload pipeline | Rejected `application/pdf` MIME at three more places + URL extension validator | Same |
| Backend → LinkedIn | Chunked PUT corrupted document uploads silently | `docs/02-linkedin-integration.md` Trap 5 |
| Document post body | Missing `title` field — LinkedIn rejected with "media type validation failed for category" | `docs/02-linkedin-integration.md` Trap 6 (auto-detect PDF → set title) |
| Thumbnail display | Backend generated thumbnail, but frontend tile rendered `<img src=media.path>` (the PDF) → broken icon | `useMediaDirectory` hook rewrites `.pdf` URLs to `_thumb.jpg` on the fly |
| Title input UX | LinkedIn settings had a `carousel_name` input only when "Post as images carousel" was checked — invisible for document posts | Built a *global* title input above the editor (see below) |
| `MediaDto.thumbnail` validator | `@IsUrl()` defaults to `require_tld: true` — `http://localhost:4007/...` has no TLD → 400 on every post that had a thumbnail | `@IsUrl({ require_tld: false })` |

## The global "Document title" input

The earlier per-integration approach failed when multiple LinkedIn accounts were selected — the title input only showed for the *currently active* channel's settings, so users either filled it for one account and not the other or didn't see it at all.

The right architecture: the title is a property of the **media**, not the channel. So it lives:

1. **In the launch store** as `pdfDocumentTitle: string` — one source of truth
2. **In the global post composer area** as a single `<Input>` that auto-appears when any attached media is a `.pdf`
3. **Injected at submit time** into every LinkedIn-flavored integration's `settings.carousel_name` — one input, N accounts, no duplication

```
┌─ Post composer ───────────────────────────────────────┐
│   [LinkedIn ●] [LinkedIn Page ●]   [Select customer]  │
│                                                        │
│   [Global / Per-channel toggle]                        │
│                                                        │
│   📝 Document title (required for PDF posts)          │ ← auto-appears
│   [______________________________________________]    │
│   Required when a PDF is attached — one title is      │
│   used for every selected channel.                     │
│                                                        │
│   [content editor + media tiles]                       │
└────────────────────────────────────────────────────────┘
```

The UI element is rendered conditionally on `globalPosts.some(v => v.media.some(m => m.path.endsWith('.pdf')))`. When the user removes the PDF, the input vanishes.

## Validation

- **Frontend**: submit is blocked with a toast if `hasGlobalPdf && !pdfDocumentTitle.trim()`. The Input also shows a red helper line "Required when a PDF is attached..." until the user types.
- **Backend (existing)**: `linkedin.provider.ts` already enforces a title when posting a document. With this UX, that fallback is rarely hit because the frontend catches the issue first.

## Where the value flows at submit time

In `manage.modal.tsx`'s submit handler:

```ts
posts: checkAllValid.map((post: any) => ({
  integration: { id: post.integration.id },
  group,
  // PDF_TITLE_INJECTION — every LinkedIn channel gets the same title
  settings: (() => {
    const baseSettings = { ...(post.settings || {}) };
    const ident = (post?.integration?.identifier || '').toLowerCase();
    const isLinkedIn = ident === 'linkedin' || ident === 'linkedin-page';
    if (isLinkedIn && hasGlobalPdf && pdfDocumentTitle.trim()) {
      baseSettings.carousel_name = pdfDocumentTitle.trim();
    }
    return baseSettings;
  })(),
  value: ...
}))
```

X / TikTok / etc. selected at the same time? They receive the regular `settings` object — the `carousel_name` is only injected for LinkedIn-flavored integrations.

## Post-publish progress (planned, not yet shipped)

The first attempt at "see post progress after submit" was a large center-screen modal with a 4-item stepper. Rejected as too obtrusive. The next iteration — currently in design — surfaces the same information **inside each post tile in the calendar**:

- 2px animated stripe at the bottom of the tile, brand-purple, visible only when `state === 'QUEUE'`
- Disappears the moment the post hits `PUBLISHED`
- Error state already uses an existing red ring + tooltip
- The calendar's existing SWR hook gets a conditional `refreshInterval` — polls every 2.5s when any post is in QUEUE, drops back to hourly when all posts are terminal

This is the universal "indeterminate progress" pattern (Material / iOS / Notion) — zero new screens, no context switch, self-resolving.
