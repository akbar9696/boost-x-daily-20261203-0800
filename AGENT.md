# boost-x-daily-20261203-0800 — agent notes

Entry for make.fun's "Boost make.fun's newest posts on X" (3 Dec 2026, $100 / top 50, deadline 4 Dec 2026 15:00 WIB).

## The entry

Up to 4 of my own posts on X, each quoting (or replying directly to) a different one of @makefunai's newest posts, all from the one public account @dioowryyy. Every post's own words carry the bounty link, @makefunai and the play code `makefun-scooter-ladybug-kite`. That same account likes each @makefunai post it answers, before submit, and keeps the like until the results are out.

Pool: @makefunai posts with id >= floor post https://x.com/makefunai/status/2127714998575321542 (Daymaker). No plain reposts, no replies to other accounts. New @makefunai posts made while entries are open join the pool at once.

Pool posts picked for this round (verified via FxTwitter, 3 Dec ~15:10 WIB — all author makefunai, standalone, not a repost, not a reply):
1. https://x.com/makefunai/status/2128392855664337310 — FULL SEND (Daniel Vassallo), 3 Dec 07:36 UTC
2. https://x.com/makefunai/status/2128330735107137993 — Fly Pieter (Pieter Levels), 3 Dec 03:29 UTC
3. https://x.com/makefunai/status/2128283798706217384 — Kleo, 3 Dec 00:22 UTC
4. https://x.com/makefunai/status/2127815299768492175 — Wave AI, 1 Dec 17:21 UTC

The 4 quote drafts (fresh words, not reused from the 2 Dec round) are in notes-builder.md next to this repo.

## Files

- `main.ts` — reads POSTS.json, validates the list (1–4 X status addresses, no duplicates), copies it byte-identical to the output directory and reads the copy back to verify. Node 22, stdlib only.
- `POSTS.json` — the 4 post addresses (placeholder until the posts are up; replaced in phase 2).
- `README.md`, `LICENSE` (MIT), `.makefun/owner.json` (payout wallet claim).

## Run

```sh
mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts
```

Must exit 0 and write identical bytes on repeated runs.
