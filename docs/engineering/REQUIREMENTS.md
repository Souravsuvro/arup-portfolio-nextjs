# Requirements completion register — arup-portfolio-nextjs

| Field | Value |
|---|---|
| Repository | [Souravsuvro/arup-portfolio-nextjs](https://github.com/Souravsuvro/arup-portfolio-nextjs) |
| Default branch | `main` |
| Visibility | public |
| Primary language | TypeScript |
| Last push seen | 2026-11-02 |
| Audit date | 2026-12-27 |
| Auditor | Requirements pass under the github-ops rules. Tree, README, and open PRs. Not a runtime test. |
| Source of truth | This file for scope. Existing non-boilerplate `AGENTS.md` / `CLAUDE.md` / `PLANNING.md` still win on contributor mechanics. |

## Purpose

Portfolio site on Next.js, deployed with Netlify (`netlify.toml`).

- **Live:** https://arup-portfolio-nextjs.vercel.app
- **Host:** Netlify config is in repo. A Vercel URL also exists. Do not remove `netlify.toml` to 'match the URL'.
- **Stack evidence:** Next.js, TypeScript, Tailwind.

## How a human or an agent must use this file

1. Do not start work that has no requirement ID below.
2. If the task is missing, add a requirement with status `NOT_STARTED` in the same PR, before the code.
3. Do not move a requirement to `DONE` without evidence (path, test command, or URL).
4. Status values: `DONE`, `PARTIAL`, `NOT_STARTED`, `FROZEN`, `OUT_OF_SCOPE`, `OPEN`, `UNVERIFIED`.
5. `OPEN` means an existing branch or pull request already tracks it. Do not start a second solution.
6. Do not merge to the default branch unless the owner explicitly says to merge.
7. Bot branches are not product branches: `dependabot/*`, `imgbot`, `gh-pages`. Never commit product work onto them.

## Branches at audit time

Human or long-lived branches (this register is committed here):

- `main` **(default)**

Bot or publish branches (left untouched on purpose):

- `dependabot/npm_and_yarn/npm_and_yarn-3937ae40ba`

## Open pull requests (do not merge from a docs pass)

- #1 Bump the npm_and_yarn group across 1 directory with 11 updates (`dependabot/npm_and_yarn/npm_and_yarn-3937ae40ba` → `main`)

## Register

### REQ-ARU-001 — Client portfolio, facts only

- **Status:** `PARTIAL`
- **Priority:** P0
- **Statement:** The site shall present Arup's work. Agents shall not replace projects, employers, or contact details from memory.
- **Rationale:** No feature README excerpt was specific enough to invent a backlog.
- **Acceptance:**
  - [x] Next.js app tree and `netlify.toml` exist
  - [ ] Content not proofed
- **Evidence:** Root tree; homepage metadata.
- **Stop rule:** Do not migrate off Next. Do not add a blog CMS.

### REQ-ARU-002 — Host files stay

- **Status:** `DONE`
- **Priority:** P1
- **Statement:** `netlify.toml` shall stay. The live Vercel URL shall not be broken by a host war.
- **Rationale:** Both signals exist.
- **Acceptance:**
  - [x] `netlify.toml` exists
  - [x] Homepage is a vercel.app URL
- **Evidence:** Tree and repository homepage.
- **Stop rule:** Do not delete either target in a cleanup.

## Toolchain — what is allowed to touch this repository

These tools are connected to the owner. They are not all in scope here.

| Tool | Rule for this repo |
|---|---|
| GitHub (`github-ops`) | Source of truth. Read this register before editing. Do not merge to the default branch, force-push, delete branches, or close issues without an explicit instruction. |
| Python PEP 8 reviewer | Does not apply. Do not reformat this repo with PEP 8 or Black. |
| Vercel | In use (`vercel.json` or a known production URL). Do not add a second host. |
| Netlify | In use (`netlify.toml`). Do not remove it in a cleanup. |
| Figma | Design reference only if a file URL is already in the repo. Do not redesign the UI from a blank file. |
| HyperFrames by HeyGen | Video only if a requirement ID in this register asks for video. |
| Metricool, Canva, Gamma | Marketing side-tools. Do not import their exports as application source, and do not put client tokens in git. |
| Whop | Not a payment rail unless a requirement names Whop. |
| ClickUp, Excalidraw, Google Drive | Notes, diagrams, and assets. They do not override this register. Do not dump Drive folders into the repo. |
| Wix | Only if this register or `wix.config.json` / `wix-blocks/` says this is a Wix app. |

If a tool is not named by a requirement, leave it alone.

## Verification note

This audit did not install dependencies, run test suites, or click through production. `DONE` means the repository already documents or contains the artifact. `PARTIAL` means the contract is written and the behavior was not re-executed. Re-check before telling a client the feature is finished.
