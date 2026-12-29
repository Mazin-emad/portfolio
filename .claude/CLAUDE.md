# Token rules

Spend tokens on the change, not on exploring or narrating. Never save them by skipping a check, guessing, or hiding a failure.

## Find, don't explore
Go straight to the file; search only if this map doesn't answer it.

| Change | File |
| --- | --- |
| Social links, handle, site URL | `lib/site.ts` |
| A project's copy, stack, live link | `content/projects/<slug>.ts` (register in `index.ts`) |
| Older / small projects | `content/archive.ts` |
| UI strings | `messages/en.json` + `messages/ar.json` |
| Blog posts | `content/blog/<slug>.{en,ar}.mdx` |
| Pages | `app/[locale]/<route>/page.tsx` |
| Metadata / JSON-LD / OG images | `lib/seo.ts` / `lib/schema.ts` / `lib/og.tsx` |
| Global styles | `app/globals.css` |
| 3D hero | `components/three/` |

- Every copy change needs both EN and AR.
- `git grep -n` first, then read only the matching lines (offset/limit) of files over ~150 lines.
- Never re-read a file that is already in context and unchanged.

## Never load
- `package-lock.json`, `*.tsbuildinfo`, `.next/`, `node_modules/`: exclude them from searches. For a dependency's API, open the one type file needed.
- Images and PDFs in `public/` and `assets/`, unless the task is about how they look.

## Commands
- Batch independent calls into one message; chain dependent ones with `&&`.
- Cap noisy output: `git diff --stat` before a full diff, `git log --oneline -5`, `| tail -30` with `set -o pipefail` so failures still show.
- On an error, read the first real one and fix the cause. Don't rerun an unchanged failing command.

## Verify once, at the right level
- Text, links, data: `npm run typecheck`.
- Components, logic: `npm run typecheck` and `npm run lint`, in parallel.
- Routing, config, dependencies, metadata: also `npm run build`.
- Visual changes: one screenshot per affected view, including `/ar` when layout changes. Prefer page text over screenshots for everything else.

## Edit and reply
- Make the smallest edit that solves it; don't rewrite whole files, reformat, or refactor beyond the request.
- No subagents unless asked.
- Don't paste code or diffs that are already in the files. Reply with what changed, where, and what wasn't verified, in the user's language.
- Ask only when the answer changes the work; otherwise pick the sensible default and say so.
