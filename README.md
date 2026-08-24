# Unified Agent Registry & AI Control Tower — mockup

Clickable prototype of the North Star: **Registry** (what exists), **Control Tower** (should it be running), **Nova** (single front door).
Single static file, no build step, no dependencies. Illustrative data only.

## Run locally

```bash
open index.html          # or: python3 -m http.server 8000
```

## Deploy to GitHub Pages

```bash
git init && git add . && git commit -m "Agent registry mockup"
gh repo create nova-agent-registry --public --source=. --push
gh api -X POST repos/:owner/nova-agent-registry/pages -f source[branch]=main -f source[path]=/
```

Or in the browser: push the repo, then **Settings → Pages → Source: main / root**. Live at
`https://<org>.github.io/nova-agent-registry/`.

## What the three views demonstrate

| View | Shows | Argument it makes |
| --- | --- | --- |
| Nova | Ask box, animated routing trace (Gateway → Nova → domain router → leaf agent), answer with attribution | Nova routes on registry descriptions, and only to certified agents |
| Registry | Canonical `Nova.<Domain>[.<Sub>].<capability>` names against platform-native names, filters for department / platform / lifecycle / period, group-by, run bars, clickable AI accuracy → detail drawer | Registry data quality is the prerequisite, not a side report |
| Control Tower | Eight top metrics, blocking data gaps (135 no department, 513 no AOP, 3 run totals), Nova hierarchy, six-phase roadmap | Accuracy and hallucination rate are Phase 2 because they need owner-supplied eval sets |

Uncertified agents deliberately show `— eval set needed` rather than a blank cell — the empty column is the point.

## Continuing in Claude Code

Suggested next prompts, roughly in order:

1. `Split index.html into components and add a vanilla router so /registry and /nova are shareable URLs.`
2. `Replace the AGENTS array with a fetch from data/agents.json, and add a script that generates that file from a ServiceNow table export CSV.`
3. `Add the agent detail page: eval run history sparkline, version history, and per-run drill-down.`
4. `Add a skills view reusing the same lifecycle and drawer, with names from the Skill Naming Standard (domain-prefixed, lower case, hyphenated).`
5. `Add an admin registration form that blocks submission when owner, department, description, entitlement scope or AOP initiative is missing.`

## Notes for the demo conversation

- Type is `DS Indigo` with an Arial/system fallback, so it renders on-brand on a Docusign machine and legibly everywhere else.
- Palette is Inkwell `#130032`, Cobalt `#4C00FF`, Mist `#CBC2FF`, Poppy `#FF5252` for blocking flags only.
- Numbers trace to the August 2026 North Star: 513 agents, ~13,042 monthly runs (+42.8%), Glean 94% / CrewAI 6%.
- Every agent row pairs the proposed canonical name with the real platform name it replaces, which is the migration story in one column.
