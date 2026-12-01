# Agent pipeline: issues to pull requests

HappyCynic repositories can hand feature work to Claude through GitHub issues. The process
lives here, in the composite action [`actions/agent-sdlc`](../actions/agent-sdlc/action.yml);
each repository opts in with a small workflow and keeps its own project rules in `CLAUDE.md`
and `openspec/`.

## How it works

1. A maintainer opens an issue describing the feature (problem, acceptance criteria, out of
   scope).
2. The maintainer adds the label **`agent:propose`**. Claude, acting as `claude[bot]`, writes an
   [OpenSpec](https://github.com/Fission-AI/OpenSpec) change for the issue (proposal, tasks,
   spec deltas) on a branch `agent/issue-<n>-<slug>`, opens a **draft** pull request, comments
   on the issue, and stops.
3. The maintainer reviews the proposal. To change it, comment on the PR and add
   `agent:propose` again, or edit it directly.
4. The maintainer adds **`agent:implement`**. Claude implements the tasks in the same PR (tests
   first), runs the repository's checks, archives the change so `openspec/specs/` is updated,
   and marks the PR ready for review.
5. The maintainer reviews, approves and squash-merges. Releases stay with the maintainer.

Labels go on the **issue**, not on the pull request: a label on a PR does not start the
pipeline. The workflow removes the trigger label when a stage ends, so adding it again re-runs that
stage.

## Guard rails

| Risk | Control |
|---|---|
| Strangers steering the agent through issues on public repositories | Only people with write access can add labels, and the action refuses to run for actors without write access. Issue text is never interpolated into the prompt; Claude reads it with `gh issue view` and is told to treat it as data. |
| Agent merging, approving, releasing or relabelling | Not in its allowed tools (`gh pr merge`, `gh pr review`, `gh api`, `gh release`, `gh label`, `git tag` are disallowed); repository rulesets block pushes to the default branch and `v*` tags; required approval from code owners. |
| The Claude token leaking through a workflow on another branch | The token is an **environment** secret in environment `agent`, which only the default branch may use. The caller's job selects that environment and passes the token to the action; a workflow edited on a branch cannot read it. (A reusable workflow cannot read a caller repository's environment secrets, which is why this is a composite action.) |
| Changes to the pipeline itself | This repository is protected like the others; callers pin the action by commit SHA, so a change here takes effect in a repository only when its pin is bumped (Dependabot does that as a reviewed PR). |

## One-time setup for the organization

1. Install the [Claude GitHub App](https://github.com/apps/claude) on HappyCynic with **Only
   select repositories**.
2. Create a Claude subscription token on a trusted machine: `claude setup-token`. Store it in
   your password manager; you will add it to each repository's `agent` environment. It uses
   the subscription's usage and expires after about a year; rotate it before then.

## Adding a repository

1. **Claude app:** add the repository to the app's selected repositories.
2. **Environment and secret** (Settings → Environments → New environment):
   - Name `agent`. Deployment branches and tags: **Selected branches**, add the default branch
     (e.g. `main`).
   - Environment secret `CLAUDE_CODE_OAUTH_TOKEN`: the token from setup step 2.

   With the GitHub CLI:

   ```sh
   repo=HappyCynic/<repo>
   gh api -X PUT "repos/$repo/environments/agent" \
     -F 'deployment_branch_policy[protected_branches]=false' \
     -F 'deployment_branch_policy[custom_branch_policies]=true'
   gh api -X POST "repos/$repo/environments/agent/deployment-branch-policies" -f name=main -f type=branch
   gh secret set CLAUDE_CODE_OAUTH_TOKEN --env agent --repo "$repo"
   ```
3. **Labels:**

   ```sh
   gh label create agent:propose --repo "$repo" --color 5319E7 --description "On the issue: agent writes a proposal, then stops for review"
   gh label create agent:implement --repo "$repo" --color 0E8A16 --description "On the issue: agent implements the approved proposal"
   ```
4. **Project rules:** a `CLAUDE.md` with the project's hard rules, setup and checks, and an
   "Issue workflow" section; OpenSpec initialised with `openspec init --tools claude` at the
   version the caller pins, with project context in `openspec/config.yaml`; baseline specs in
   `openspec/specs/`. `CODEOWNERS` should require the maintainer's review for `CLAUDE.md`,
   `.claude/`, `openspec/config.yaml` and `.github/` (and `design-system/` when the
   repository uses the design system).
5. **Rulesets:** on the default branch, require a pull request with one approval from code
   owners (dismiss stale approvals), the CI checks, and squash merging only; bypass only for
   the admin role and only for pull requests. Do **not** require signed commits: GitHub checks
   every commit in the PR, and `claude[bot]`'s branch commits are unsigned. Squash merging
   still keeps the default branch signed, because GitHub creates and signs each squash commit.
   Add a tag ruleset so only admins can create `v*` tags.
6. **Caller workflow** at `.github/workflows/agent.yml`:

   ```yaml
   name: agent
   on:
     issues:
       types: [labeled]
   permissions: {}
   jobs:
     stage:
       if: github.event.label.name == 'agent:propose' || github.event.label.name == 'agent:implement'
       runs-on: ubuntu-latest
       environment: agent # holds CLAUDE_CODE_OAUTH_TOKEN; only the default branch may use it
       timeout-minutes: 60
       concurrency: # one stage per issue at a time
         group: agent-${{ github.event.issue.number }}
         cancel-in-progress: false
       permissions:
         contents: read # the agent pushes with the Claude app's token, not this one
         issues: write # clear the trigger label afterwards
         id-token: write # Claude GitHub App token exchange
       steps:
         - uses: HappyCynic/.github/actions/agent-sdlc@<commit-sha> # pin; Dependabot bumps it
           with:
             claude_code_oauth_token: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}
             openspec_version: 1.13.2 # must match CLAUDE.md
             setup_uv: true # Python + uv projects
             setup: uv python install 3.14 && uv sync --frozen --all-groups
             allowed_tools: Bash(uv:*)
             model: claude-opus-5-5 # optional; empty = Claude Code's default for the account
             design_system: true # optional; keeps design-system/ in step with the master
   ```

   `model` takes a Claude model id. To use different models per stage, pass an expression,
   e.g. `${{ github.event.label.name == 'agent:propose' && 'claude-opus-5-5' || 'claude-sonnet-5-5' }}`.
   Runs use the subscription behind the token, so the models available depend on its plan.
   `design_system: true` is for repositories with a user interface in the Happy Cynic brand;
   see [Design system](#design-system).
7. **First run:** open a small issue, add `agent:propose`, and check that the draft PR, the
   issue comment and the commits come from `claude[bot]`. The first workflow run by
   `claude[bot]` on a pull request may need approval under Actions settings for first-time
   contributors.

## Weekly maintenance

The composite action [`actions/agent-maintenance`](../actions/agent-maintenance/action.yml)
prepares one maintenance pull request per repository per week. Dependabot proposes updates
(Mondays 06:00 America/Chicago, 14-day cooldown); the maintenance run, the same evening, has
Claude as `claude[bot]`:

1. fold the open Dependabot pull requests that are patch, minor or digest-only updates and pass
   CI into one branch, `maint/<date>` (failing and major ones stay open and are reported);
2. add security fixes Dependabot has not proposed (`pip-audit`, `npm audit`);
3. run the checks in `CLAUDE.md`, dropping any single update that breaks them;
4. for versioned repositories, bump the patch version and add a dated `CHANGELOG.md` section;
5. open the pull request, with `Supersedes #N` for each folded Dependabot pull request and,
   for versioned repositories, a link that creates the release tag once it is merged; then stop.

The maintainer approves and squash-merges the pull request (GitHub Mobile works; the code
owner review request arrives as a notification), Dependabot closes the folded pull requests,
and, for versioned repositories, the maintainer taps the link in the pull request to publish
the release, which creates the `vX.Y.Z` tag. The agent cannot merge or tag: the allowed tools
exclude it, and the rulesets let only the admin role merge without a code owner approval or
create `v*` tags. `claude[bot]` is not an admin.

Caller workflow at `.github/workflows/maintenance.yml` (same `agent` environment and token as
the issue pipeline):

```yaml
name: maintenance
on:
  schedule:
    - cron: "44 0 * * 2" # Mon 18:44 Chicago standard time (19:44 daylight time), after Dependabot
  workflow_dispatch:
permissions: {}
jobs:
  maintenance:
    runs-on: ubuntu-latest
    environment: agent # holds CLAUDE_CODE_OAUTH_TOKEN; only the default branch may use it
    timeout-minutes: 60
    concurrency:
      group: maintenance
      cancel-in-progress: false
    permissions:
      contents: read # the agent pushes with the Claude app's token, not this one
      id-token: write # Claude GitHub App token exchange
    steps:
      - uses: HappyCynic/.github/actions/agent-maintenance@<commit-sha> # pin; Dependabot bumps it
        with:
          claude_code_oauth_token: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}
          versioned: "true" # "false" for websites
          publishes: pushes the main container image to GHCR
          setup_uv: true # Python + uv projects; or node_version: "22" for npm projects
          setup: uv python install 3.14 && uv sync --frozen --all-groups
          allowed_tools: Bash(uv:*),Bash(uvx pip-audit:*) # or Bash(npm:*)
          model: claude-opus-5-5
```

Each repository's `.github/dependabot.yml` sets `day: monday`, `time: "06:00"` and
`timezone: America/Chicago` on every update so the pull requests exist before the run.

## Design system

The master copy of the Happy Cynic design system lives in
[`design-system/`](../design-system/README.md) here, and changes only by pull request to this
repository. A repository that passes `design_system: true` keeps a copy at `design-system/`:

- At the start of each stage, once on its branch, the agent runs `sync-design-system`
  (shipped with the action). It replaces `design-system/` with the master at the commit the
  caller pins, records that commit in `design-system/SOURCE`, and the agent commits any
  difference on its own before other work. The agent never edits the copy by hand.
- A change to the master reaches a repository when its pin is bumped (Dependabot's
  `github-actions` update) and the next agent run syncs it, inside a reviewed pull request.
- To seed a copy by hand, run `actions/agent-sdlc/sync-design-system` from a checkout of this
  repository, in the target repository's root.

## Rotating the Claude token

The token lives in each repository's `agent` environment (an organization secret would be
readable by workflows on any branch). Create a new one with `claude setup-token`, then:

```sh
read -rs TOKEN   # paste the new token
for repo in pv-icloud; do   # every repository that uses the pipeline
  printf %s "$TOKEN" | gh secret set CLAUDE_CODE_OAUTH_TOKEN --env agent --repo "HappyCynic/$repo"
done
unset TOKEN
```

## Changing the pipeline

Edit `actions/agent-sdlc/action.yml` here through a pull request, then bump the pinned SHA in each repository
(Dependabot's `github-actions` updates do this). Keep `anthropics/claude-code-action` and the
other actions pinned to commit SHAs, and prefer releases at least two weeks old.
