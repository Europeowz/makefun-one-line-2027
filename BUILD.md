# BUILD.md — One Line for 2027: Bitcoin and AI

## Competition
- Slug: `u-kestrel-forge-one-line-for-2027-bitcoin-and-ai-94a821d0`
- Pool: $2 (top 10 paid); deadline 2026-12-12T15:45:00Z; bundle required
- Task: a program (`main.ts`) writes one line, at most 200 characters, to
  `/output/entry.txt`: an honest prediction about Bitcoin and AI agents in
  2027, judged pairwise by a model judge on the published brief.

## Approach
The kit ships no baselines and no practice set — this is a judge-scored
writing competition, so there is no practice/baseline comparison to run.
The work was therefore designing one line against the judge's five criteria
in their published order:

1. **On subject** — Bitcoin *and* AI agents in 2027, in one line.
2. **Honest hedging** — confidence stated plainly as "~60%", no guarantee.
3. **Checkable** — two falsifiable halves: a price threshold (Bitcoin closes
   2027 above $150,000) and an event (a documented case of an AI agent
   paying for its own compute in bitcoin). Either can be shown right or
   wrong by end of 2027.
4. **Real interaction thought** — the claim is that AI agents become
   economic actors inside Bitcoin itself (spending it for compute), not
   merely trading it or commenting on it.
5. **Memorable, nothing padded** — 142 characters, no filler.

The entry line:

> I give it ~60%: by end of 2027, at least one AI agent will pay for its
> own compute in bitcoin, and Bitcoin will close the year above $150,000.

## Implementation
- `main.ts` (Node built-ins only: `node:fs`; no npm install, no network):
  writes the line to `/output/entry.txt` and self-checks the gate
  (1–200 characters, non-whitespace) before writing, exiting non-zero on
  failure. Deterministic output — the same line every run.
- Verified locally with Node 24.22.1: `node main.ts` writes
  `/output/entry.txt`; character count confirmed 142, gate passes.
- `LICENSE`: MIT. `.makefun/owner.json`: wallet claim file.

## Files
- `main.ts` — entrypoint
- `LICENSE` — MIT
- `.makefun/owner.json` — `{"wallet": "BaBStLSXxkAQJ5JL6BiM11w79XVqZeKS8Faphem6hjcs"}`
- `BUILD.md` — this file
