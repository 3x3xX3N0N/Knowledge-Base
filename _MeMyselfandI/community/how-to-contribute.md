# How to contribute

> Status as of 2026-12-03 · Sources: org-github-profile, pick-your-ai-leaderboard, pick-your-ai-education, pick-your-ai-volunteers, Dec 2 all-hands · Visibility: private-derived

## A plain path for newcomers

1. **Say hello on Discord** and come to the weekly meeting (Tuesdays, 7 PM ET). Ask which area needs help. See [communication.md](communication.md).
2. **Make a GitHub account** if you do not have one. Anyone with an account can open issues and suggest changes.
3. **Pick a repo.** The org profile offers three starting points ([profile](https://github.com/Pick-Your-AI/.github/blob/main/profile/README.md)):
   - Research: the [research contribution guide](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/main/CONTRIBUTING.md) and research board (Project #1)
   - Application (the website): the [website contribution guide](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/main/CONTRIBUTING.md)
   - Recognition: the [leaderboard](https://github.com/Pick-Your-AI/pick-your-ai-leaderboard/blob/main/README.md) and Project #6
   Other areas (funding, market research, mobile apps) each have their own CONTRIBUTING file.
4. **Find or open an issue** for the work, and agree in the issue who owns it before you start. The person in the issue's "Assignees" field owns it.
5. **Suggest your change as a pull request** (see the two routes below). Someone other than you must approve it before it is merged.
6. **Follow the [Code of Conduct](https://github.com/Pick-Your-AI/.github/blob/main/CODE_OF_CONDUCT.md).** Be respectful, cite sources honestly, and welcome newcomers.

## What the official rules say

From the org [CONTRIBUTING](https://github.com/Pick-Your-AI/.github/blob/main/CONTRIBUTING.md):

| Role | Who | Can do |
|---|---|---|
| Contributor | Anyone with a GitHub account | Fork a repo, open issues, open pull requests from the fork |
| Early contributor | `early-contributors` team | Push branches named `contrib/<your-login>/<topic>` in research, website, leaderboard, android and apple; review PRs; cannot merge |
| Maintainer | The repo's maintainer team | Push any branch, merge approved PRs |
| Organization admin | Org owners | Everything; bypass only in emergencies |

- Every PR into `main` needs one approval from someone other than its author.
- Never share keys or tokens. Do not post credentials or personal data in issues.
- Each repo's own CONTRIBUTING adds its rules. Most require sources for every claim and say "Unknown" rather than inventing facts.

**Two routes for your change:**
- *Not an early contributor:* fork the repo on GitHub, make the change in your fork (the web editor works), then open a pull request.
- *Early contributor:* the command-line steps in the [org CONTRIBUTING](https://github.com/Pick-Your-AI/.github/blob/main/CONTRIBUTING.md) (`gh`, `git switch -c contrib/...`).

**Stuck or need a decision?** [SUPPORT](https://github.com/Pick-Your-AI/.github/blob/main/SUPPORT.md) says to search the issues first. If that does not help, escalate in this order: repository team → maintainer → lead maintainer → parent teams → org owner (CompleteDotTech on GitHub).

**Reporting a conduct problem:** use GitHub's "Report content", or contact an org owner privately.

## Gaps (what the official docs do not cover)

- **No mention of Discord, the Tuesday meeting or Discussions** in any public guide.
- **Assumes command-line Git.** The early-contributor steps need `gh` and SSH. There is no browser-only guide for people new to GitHub.
- **No "good first issue" labels or mentoring path** are mentioned anywhere in the docs.
- **Onboarding repos are empty.** [Education](https://github.com/Pick-Your-AI/pick-your-ai-education/blob/main/README.md) promises "contributor onboarding" and [volunteers](https://github.com/Pick-Your-AI/pick-your-ai-volunteers/blob/main/README.md) promises intake and placement; neither has content.
- **Non-coding roles** (marketing, events, sales, writing) have no starting point.
- **Security link broken.** Every repo's nav bar links to an org SECURITY.md that does not exist. Until it is added, use the [research repo's security policy](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/main/SECURITY.md), which the profile also points to.
- **Mixed signals on volunteer coordination.** The sustainability CONTRIBUTING sends volunteer coordination to the private `internal-discussion` repo, while a public volunteers repo also exists.
- **The profile lists only six repos.** The org has more than 20, so many areas cannot be found from the front page.
