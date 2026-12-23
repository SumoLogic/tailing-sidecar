---
name: upgrade-tailing-sidecar
description: Release a new tailing-sidecar version and roll it out. Takes a version (e.g. 0.21.2), runs the prepare-release.yml workflow, opens the development and production PRs in Sanyaku/collections-gitops, and files the SCR (SUMO System Change) in Jira. Use when someone asks to release, upgrade or roll out tailing-sidecar / tailing-sidecar-operator.
argument-hint: <version, e.g. 0.21.2>
allowed-tools: Bash(gh *), Bash(git *), Bash(curl *), Read, mcp__atlassian__createJiraIssue, mcp__atlassian__editJiraIssue, mcp__atlassian__getJiraIssue, mcp__atlassian__atlassianUserInfo
---

# Upgrade tailing-sidecar

Releases `SumoLogic/tailing-sidecar` at a new version, then prepares its rollout through
`Sanyaku/collections-gitops` with a matching SCR. Reference run:
release 0.21.1, gitops PRs
[#1804](https://github.com/Sanyaku/collections-gitops/pull/1804) (dev) /
[#1805](https://github.com/Sanyaku/collections-gitops/pull/1805) (prod), SCR
[SUMO-300693](https://sumologic.atlassian.net/browse/SUMO-300693).

Constants:

| Name | Value |
|---|---|
| Source repo | `SumoLogic/tailing-sidecar` |
| GitOps repo | `Sanyaku/collections-gitops` (base branch `master`) |
| GitOps files | `development/tailing-sidecar-operator/Chart.yaml`, `production/tailing-sidecar-operator/Chart.yaml` |
| Helm repo index | `https://sumologic.github.io/tailing-sidecar/index.yaml` |
| Jira site | `sumologic.atlassian.net` |

## Rules

- Ask before every outward step: triggering the workflow, merging, publishing the release, opening PRs, creating the SCR. Show what will be sent first.
- Never merge gitops PRs or sync ArgoCD. Those happen after CMB approval and are listed in the SCR as implementation steps for a human.
- If any step fails, stop and report the exact error. Do not work around it by editing workflows or force-pushing.
- Use `-R <repo>` on every `gh` call so it works from any directory.

## Step 0: Inputs and preflight

1. `VERSION` = the argument with any leading `v` removed. If none is given, ask for it. It must match `^[0-9]+\.[0-9]+\.[0-9]+$`.
2. Check `gh auth status` works and has access to both repos (`gh repo view <repo>`).
3. Check the tag doesn't exist yet: `gh api repos/SumoLogic/tailing-sidecar/git/ref/tags/v$VERSION` should 404. If it exists, ask whether the release is already done. If so, skip to Step 2.
4. Read the version currently deployed (`PREV_VERSION`) from both gitops `Chart.yaml` files. Each file has two `version:` lines. The top-level one is the wrapper chart's own version (e.g. `0.20.5`); **leave it alone**. Use the one under `dependencies: - name: tailing-sidecar-operator`:
   `gh api repos/Sanyaku/collections-gitops/contents/<path> -H "Accept: application/vnd.github.raw"`.
   If dev and prod differ, say so and ask how to proceed.
5. Show what goes into the release: `gh api repos/SumoLogic/tailing-sidecar/compare/v$PREV_VERSION...main -q '.commits[].commit.message | split("\n")[0]'`. Confirm the plan with the user.

## Step 1: Release

1. Trigger the workflow:
   `gh workflow run prepare-release.yml -R SumoLogic/tailing-sidecar --ref main -f version=$VERSION`
2. Find the run (`gh run list -R SumoLogic/tailing-sidecar --workflow prepare-release.yml -L 1 --json databaseId,status,url`) and wait for it with `gh run watch <id> -R SumoLogic/tailing-sidecar --exit-status` (run in the background; it takes a few minutes).
3. Get the release PR: `gh pr list -R SumoLogic/tailing-sidecar --head prepare-release-$VERSION --json number,url`.
   Show its CHANGELOG diff (`gh pr diff`). Tell the user it needs review and approval. Merge only if they ask and branch protection allows it (`gh pr merge <n> --squash`). Otherwise wait for them to say it's merged.
4. After merge, **Finalize Release** tags `v$VERSION`, creates a draft GitHub release and triggers **Releases Otelcol** (`release_builds_otelcol.yaml`). Wait for that build run on ref `v$VERSION` to succeed.
5. Confirm the chart is published: `curl -fsSL https://sumologic.github.io/tailing-sidecar/index.yaml | grep -c "version: $VERSION"` should be ≥ 1 (Pages can lag a few minutes; retry).
6. Ask whether to publish the draft release, then run `gh release edit v$VERSION -R SumoLogic/tailing-sidecar --draft=false`.

## Step 2: GitOps PRs (development, then production)

For each `ENV` in `development`, `production`:

1. Branch `chore/tailing-sidecar-$VERSION-$ENV` off `master` in a temp clone
   (`gh repo clone Sanyaku/collections-gitops /tmp/collections-gitops -- --depth 1`, reuse it if present and `git fetch`/reset to `origin/master`).
2. In `$ENV/tailing-sidecar-operator/Chart.yaml`, change only the dependency's `version:` line (the indented one under `dependencies:`, not the top-level chart version) from `$PREV_VERSION` to `$VERSION`. Check with `git diff` that exactly one line changed.
3. Commit `chore: upgrade tailing sidecar to $VERSION ($ENV)`, push and open the PR against `master`, title `chore: upgrade tailing sidecar to $VERSION ($ENV)`, using the repo's template:

   ```markdown
   ##### What is the change (mandatory)?
   Upgrade tailing-sidecar-operator in <ENV> from <PREV_VERSION> to <VERSION>.

   ##### Why are you doing it (mandatory)?
   <one line, e.g. "Picks up CVE fixes (VM-xxxx)" or the release highlights>
   Release notes: https://github.com/SumoLogic/tailing-sidecar/releases/tag/v<VERSION>

   ##### Does this change require an SCR (mandatory)? ([Change Management Process Reference](https://sumologic.atlassian.net/wiki/spaces/MAIN/pages/1601341903/Change+Management))

   - [x] Yes, because the PR modifies configurations in long/production(s).
       - SCR Link: TBD
   - [ ] No, because the change is limited to EpDs/Stag.
   ```

   Ask the user for the "why" line, and suggest one from the changelog.
4. Record `DEV_PR` and `PROD_PR` URLs.

## Step 3: SCR

Create a Jira issue with `mcp__atlassian__createJiraIssue` (cloudId `sumologic.atlassian.net`), modeled on SUMO-300693.
Ask the user for the two **CMB approvers** and the **CMB meeting notes** link (a Slack thread). Leave them empty if not known yet, and say they must be filled in before CMB.

| Field | Id | Value |
|---|---|---|
| Project / type | | `SUMO` / `System Change` |
| Summary | | `Upgrade Tailing Sidecar Operator to v<VERSION>` |
| Description | | `Upgrades tailing-sidecar-operator from <PREV_VERSION> to <VERSION>.` plus the release notes link |
| Components | | `Kubernetes Collection` |
| Labels | | `opensource_collection`, `opensource_gardener`, `zaidan_collection` |
| Assignee | | current user (`atlassianUserInfo`) |
| Justification for change | `customfield_10493` | `Upgrade tailing-sidecar-operator from <PREV_VERSION> to <VERSION>` + the "why" line |
| Implementation steps | `customfield_10498` | see below |
| Back out steps | `customfield_10500` | see below |
| Verification Steps | `customfield_10499` | see below |
| Prior Testing Performed | `customfield_10501` | ask; default `testing on stag` |
| CMB Meeting notes | `customfield_10502` | from user |
| CMB Approver 1 / 2 | `customfield_10503` / `customfield_10504` | from user |
| Risk | `customfield_10495` | `{"value": "Low"}` (ask if the release has breaking changes) |
| Downtime | `customfield_10496` | `{"value": "false"}` |
| Security Impact Analysis Required | `customfield_10491` | `{"value": "No"}` |
| Schedule requirements | `customfield_10494` | `{"value": "Create SOP"}` |
| Area | `customfield_10454` | `{"value": "Collection"}` |
| Deployment | `customfield_10461` | `{"value": "Stag"}` |
| Required For Deployments | `customfield_10468` | `[{"value": v}]` for each of Dub, Fed, Fra, Kor, Long, Mon, Prod, Syd, Tky, US2, ZRH |
| Customer(s) | `customfield_10620` | `Internal` |
| IMCTY link | `customfield_10489` | `N/A` |

Implementation steps:

```
* Create new release <VERSION>: https://github.com/SumoLogic/tailing-sidecar/releases/tag/v<VERSION>
* Merge <DEV_PR>
* Sync long: https://zaidan-dev.sumologic.net
* Wait 24 hours
* Merge <PROD_PR>
* Sync prod: https://zaidan-prod.sumologic.net
* Sync fed: https://zaidan-fed.sumologic.net
```

Back out steps:

```
* Revert <PROD_PR>
* Sync prod: https://zaidan-prod.sumologic.net
* Sync fed: https://zaidan-fed.sumologic.net
* Revert <DEV_PR>
* Sync long: https://zaidan-dev.sumologic.net
```

Verification Steps:

```
Ensure that the test is running correctly and logs are visible in Sumo: https://github.com/Sanyaku/collections-gitops/blob/master/development/tailing-sidecar-operator/templates/tailing-sidecar-operator-test.yaml

Query: deployment="test-tailing-sidecar-operator"
```

Show the full field set to the user before creating it. If create rejects some custom fields (e.g. they're not on the create screen), create with the core fields, then set the rest with `editJiraIssue`, and confirm with `getJiraIssue`.

## Step 4: Link the SCR back

Replace `SCR Link: TBD` with the SCR URL in both gitops PR bodies (`gh pr view --json body` → edit → `gh pr edit --body-file`).

## Final report

Report the release URL, both gitops PRs, the SCR key/URL, and what's left for humans:
CMB approval → merge dev PR → sync long → wait 24h → merge prod PR → sync prod and fed → verify logs → close the SCR.
