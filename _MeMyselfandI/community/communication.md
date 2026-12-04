# Communication: where things go

> Status as of 2026-12-04 (code checked) · Sources: Dec 1 all-hands, internal-discussion meeting templates, org-github-profile, pick-your-ai-leaderboard · Visibility: private-derived

| You want to... | Go to | Notes |
|---|---|---|
| Chat, ask a quick question, find people | **Discord** (the project server) | Use your Discord display name. Meeting notes use Discord names only |
| Hear updates, raise blockers, agree decisions | **Weekly meeting, Tuesdays 7 PM ET** | Raw transcripts stay private; only cleaned-up notes and action items are shared |
| Suggest an idea, ask how to do something, share a how-to | **GitHub Discussions**, where switched on | Decided Dec 1. See the limits below |
| Track a piece of work, report a bug | **GitHub issue** in the repo that owns the work | The issue's Assignees field shows the owner |
| Propose an actual change | **Pull request** | Needs one approval from someone else ([org CONTRIBUTING](https://github.com/Pick-Your-AI/.github/blob/main/CONTRIBUTING.md)) |
| Ask a public governance question | Issues in the `.github` repo | Per [SUPPORT](https://github.com/Pick-Your-AI/.github/blob/main/SUPPORT.md) |
| Report a conduct problem | GitHub "Report content", or an org owner privately | Per the [Code of Conduct](https://github.com/Pick-Your-AI/.github/blob/main/CODE_OF_CONDUCT.md) |
| Report a security problem | **Privately**, never in a public issue | The org SECURITY.md that 9 public repos link to does not exist; use the [research security policy](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/main/SECURITY.md) |

## Discussions: only partly set up

The Dec 1 decision was that Discussions are for suggestions and how-tos, while issues and pull requests are for work. As of 2026-12-03, Discussions are switched on in only three repos:

- pick-your-ai-android
- pick-your-ai-education (the natural home for how-tos)
- internal-discussion (private; members only)

They are **off** everywhere else, including the website, research and `.github` repos. No public guide mentions Discussions yet. [SUPPORT](https://github.com/Pick-Your-AI/.github/blob/main/SUPPORT.md) still sends public governance questions to `.github` issues and project questions to the repo that owns the work.

## Public vs private

- `internal-discussion` is the private members' repo. Meeting templates and volunteer coordination live there. Do not link private issues from public pages: outsiders get a "not found" page. The public schema and voice-builder READMEs already do this.
- Never post credentials, personal contact details or security details in public issues, Discussions or Discord channels that the public can see.
- The "who we are" page (run by CompleteTech) lists people only if they opt in.

## Gaps

- No public doc mentions Discord, its invite link, or the Tuesday meeting.
- No written rule for when a Discord conversation should become an issue. Suggested habit: once something is a real task with an owner, open an issue and link to it from Discord.
- Turning on Discussions in more repos (or choosing one central repo for them) is not decided.
- Meeting roles (for example who takes notes) are not documented publicly.
