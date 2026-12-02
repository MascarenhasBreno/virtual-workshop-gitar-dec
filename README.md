# Gitar workshop: Boxoffice

Boxoffice is the ticketing API behind a small venue's website. Customers buy tickets, each ticket carries a QR code, and gate staff scan it at the door. In this workshop you open three pull requests in your own fork and watch [Gitar](https://gitar.ai), Sonar's AI code verification agent, review all three and apply fixes. In Stage 3, GitHub merges the fixed pull request once its tests pass, because you turned on auto-merge. Findings and fixes can differ a little between runs.

| Stage | What you'll see | Branch |
|---|---|---|
| 1 | An out-of-the-box review, then a fix from one comment | `stage-1` |
| 2 | How a short `.gitar/` instruction and rule change a review | `stage-2` |
| 3 | A failing CI run, diagnosed and fixed by Gitar, then merged by GitHub's auto-merge | `stage-3` |

Gitar talks to you in two places on each pull request. Its dashboard comment is one summary comment on the **Conversation** tab, which Gitar updates as the review goes and sometimes replaces with a new copy. An inline finding is a comment Gitar leaves on a specific line of code. It can show up above the dashboard comment, so scroll the whole tab.

Joining late? Do everything up to and including "Open the three pull requests", then pick up at whichever stage is on the shared screen. The stages don't depend on each other.

If your browser offers to translate GitHub or Gitar, say no. The button names in this README are the English ones.

## Before you start

If anything in this section blocks you, follow along on the shared screen.

Fork into your personal GitHub account rather than a company organization. An organization owner has to approve the Gitar install there, and organizations can turn off Actions on forks. If the avatar at the top right of GitHub belongs to a work or managed account, open a private window, sign in with your personal account, and use that window for everything.

Pick an account you've had for a while. Gitar may not let a GitHub account sign up if it's brand new, with no repos or followers. If Gitar says your account "has been flagged as ineligible", use an older account.

Sign in at [app.gitar.ai](https://app.gitar.ai) first and connect GitHub from inside Gitar, so the install is linked to your Gitar account. Gitar shows your workspace name at the top left. If that's your company's workspace, don't connect anything. Sign out and sign back in with your personal GitHub account in a private window.

Eligible new Gitar organizations get a 14-day Pro trial, which starts when the organization connects its first repository. If you've used Gitar before, your trial may be over. The Free plan doesn't review pull requests, so in that case follow along on the shared screen.

If GitHub asks which repositories Gitar can access, choose **All repositories**. Your fork then shows up in Gitar after you click **Sync all** (**Refresh** in the older gear-icon layout), with no extra access step. **Only select repositories** makes you pick at least one repository, and your fork doesn't exist yet. If you pick it anyway, add the fork afterwards in "Connect Gitar to your fork" below, where GitHub may ask for your password or a verification code.

## Set up your fork

1. On this repo's page, click **Fork**. Keep the repository name, uncheck **Copy the `main` branch only** (it starts checked), and click **Create fork**. Your fork's page should show **4 branches**.
2. In your fork, open the **Actions** tab and click **I understand my workflows, go ahead and enable them**. You should see a workflow called **Test** in the list. Do this before you open any pull requests, because `test` doesn't run on pull requests opened while Actions is off.

## Connect Gitar to your fork

1. In Gitar's left sidebar, click **Settings** to expand it, then click **Repositories**.
2. Stay on the **Connected repositories** tab and type `virtual-workshop-gitar-dec` in **Search repositories**. The list can be long, so search instead of scrolling. The search is fuzzy, so other repositories may match too. Pick `<your-username>/virtual-workshop-gitar-dec`, and check that its **Enabled** switch is on.
3. Not listed? Open the **Code hosts** tab, click **Sync all**, and search again on **Connected repositories**.
4. Still not listed after a minute? Gitar's GitHub App can't see your fork yet. Follow the last paragraph of this section.

Gear icon at the top right and no left sidebar? You have Gitar's older layout. Click the gear to open **Settings**, then open **Configuration**. Under **Repositories**, click **Refresh** and type `virtual-workshop-gitar-dec` in **Search repositories...**. Your fork should have its **Enabled** box checked. Leave the red **Disable all (N)** button alone.

If your fork still isn't listed in either layout after you click **Sync all** (or **Refresh**) and wait a minute, open GitHub's **Settings > Applications > Installed GitHub Apps** and click **Configure** next to **Gitar Bot**. GitHub may ask you to confirm access with your password or a verification code first. Add your fork to the repositories Gitar can access, save, then click **Sync all** (or **Refresh**) in Gitar again. Can't find any of this? Type what you see in the chat.

## Open the three pull requests

GitHub's **New pull request** button in your fork opens a page aimed at the original `sonar-samples` repo, every time. Skip it and open each compare page by its address instead, which already points at your fork.

1. In your browser, open `https://github.com/<your-username>/virtual-workshop-gitar-dec/compare/main...stage-1`, with your own GitHub username in place of `<your-username>`. The page shows **base: main** and **compare: stage-1**, and no **base repository** dropdown.
2. Check where this pull request will land: the address bar must start with `github.com/<your-username>/virtual-workshop-gitar-dec/`, and the top left of the page must read `<your-username> / virtual-workshop-gitar-dec`. If either one says `sonar-samples`, fix the username in the address. Pull requests from earlier runs of this workshop have landed in the original repo by mistake.
3. Click **Create pull request**. GitHub fills in the title and description from the branch's commit. Keep both, take one more look at the address bar, and click **Create pull request** again.
4. Under the new pull request's title, GitHub should say it wants to merge into `main` from `stage-1`. If it says `sonar-samples:main` instead, close that pull request and start again from step 1.
5. Repeat steps 1 to 4 with `stage-2` and then `stage-3` at the end of the address.

If that address doesn't load, use the backup: in your fork, open **Pull requests > New pull request**, open the **base repository** dropdown, and pick `<your-username>/virtual-workshop-gitar-dec`. The dropdown goes away, leaving a **compare across forks** link. Reload, run the check in step 2, then set **base** to `main` and **compare** to the stage branch. Repeat the switch for each stage, because **New pull request** goes back to `sonar-samples` every time.

You should now have three open pull requests in your fork. Their numbers may not match the stage numbers, so tell them apart by title, or by the `stage-N` branch shown under the title. Within 2 to 3 minutes each one shows a `test` check: green on Stages 1 and 2, red on Stage 3. Gitar starts reviewing all three on its own.

## Stage 1: out-of-the-box review, then `gitar fix`

Read the diff while Gitar reviews it. Gitar's first review usually lands in a minute or two, sometimes longer, as a dashboard comment plus an inline finding.

On the **Conversation** tab, find Gitar's inline finding, type `gitar fix` in the **Reply** box under it, and click **Comment**. Within a couple of minutes you should see a new commit from Gitar on the pull request. Its title may not say what changed, so open the commit and check which files it changed and whether its `test` check is green. Leave this pull request open and unmerged.

## Stage 2: teach Gitar your team's rules

Before you read the review, open the pull request's **Files changed** tab and read the two files under `.gitar/`.

An instruction in `.gitar/review/` changes what the review looks for. A rule in `.gitar/rules/` makes Gitar take an action when a pull request event matches, and the action here is posting a comment.

Back on the **Conversation** tab, you should see Gitar's inline finding, which cites the instruction file, and a separate comment that the rule posted. The finding's label may differ from the instruction file's wording, for example Bug where the file asks for Important. In the dashboard comment, expand **Verification**. The **Rules** row only counts actions, for example "1 action taken". That action is the rule's separate comment.

Stage 2 is review only, so don't fix or merge it.

## Optional: merge controls for Stage 3

To run Stage 3's merge yourself, you need both settings below. Set them up any time after your three pull requests are open and before Stage 3. Otherwise, follow along on the shared screen. Nothing changes in Gitar's settings.

1. In your fork, open **Settings > General**, scroll to **Pull Requests**, and check **Allow auto-merge**. GitHub saves it as soon as you check it.
2. Open **Settings > Rules > Rulesets > New ruleset > New branch ruleset** and fill it in like this. Leave every field not listed at its default.

   | Field | Value |
   |---|---|
   | Ruleset name | `require-tests` |
   | Enforcement status | Choose **Active**, not **Evaluate** (it starts on **Disabled**). **Evaluate** saves but doesn't enforce the check |
   | Bypass list | Empty |
   | Target branches | **Add target > Include default branch** |
   | Restrict deletions | Checked (default) |
   | Block force pushes | Checked (default) |
   | Require a pull request before merging | Unchecked |
   | Require status checks to pass | Checked |
   | Require branches to be up to date before merging | Unchecked (default) |
   | Status checks | Click **Show additional settings** if the checks list is hidden, then **Add checks**, type `test`, and select **test** (GitHub Actions) |

   Click **Create**. GitHub may ask you to confirm access with your password, passkey, or two-factor code before it saves the ruleset. You should then see `require-tests` in the rulesets list. The picker lists `test` only after it has run, so wait for the first `test` run on your pull requests. If you only see **Add manually**, no run has finished yet. You can also run **Actions > Test > Run workflow** on `main`, then search again. No `test` run after 5 minutes? Follow the shared screen for Stage 3.

The ruleset is what makes GitHub wait for a green `test` check before it merges.

## Stage 3: CI failure, then a fix and an automatic merge

The pull request's `test` check is red. Open Gitar's dashboard comment and read its analysis of the failed CI run first, because applying the fix replaces it.

If you set up the merge controls, turn on auto-merge first, then comment. **Enable auto-merge** only appears on a pull request in your own fork.

1. Scroll to the merge box at the bottom of the **Conversation** tab. If it shows **Enable auto-merge**, go on to step 2. If it shows **Merge pull request** while `test` is red, stop and don't click it: your ruleset isn't active. Open **Settings > Rules > Rulesets**, open `require-tests`, set **Enforcement status** to **Active** (not **Evaluate**), and click **Save changes**. Then reload the pull request, or follow the shared screen.
2. GitHub doesn't ask for a merge method on its own. Click the dropdown arrow next to **Enable auto-merge**, choose **Squash and merge**, click **Enable auto-merge (squash)**, then click **Confirm auto-merge (squash)**.
3. Post a new comment on the **Conversation** tab with this one line. Use the copy button on the block.

```text
gitar auto-apply:on
```

Paste it exactly as shown. With a space after the colon, Gitar doesn't recognize the command.

Within a few minutes Gitar pushes a fix commit, and `test` runs again on it. Once `test` is green, GitHub merges the pull request, because you turned on auto-merge. You chose to merge on green CI, so now open what merged: open Gitar's commit and check that it changed application code. If you skipped the merge controls, don't comment and don't click **Merge pull request**. Watch this part on the shared screen.

After a fix, Gitar's dashboard may say **Approved**. That's Gitar's own summary of its review. It isn't a GitHub approval, and it isn't what merges the pull request.

No fix commit after 10 minutes? Leave it armed. GitHub merges the pull request on its own once Gitar's fix lands and `test` is green.

## Troubleshooting

| Problem | What to do |
|---|---|
| Your fork only has `main` | Delete the fork (its **Settings** page, at the bottom), then fork again with **Copy the `main` branch only** unchecked |
| Pull request opened on `sonar-samples` instead of your fork (its address starts with `github.com/sonar-samples/`) | Close it. Open `github.com/<your-username>/virtual-workshop-gitar-dec/compare/main...stage-N` with your username and the stage number, and check that the address bar and the top left both show `<your-username>` before you create it |
| Gitar says it isn't allowed to push to a forked pull request | The pull request isn't in your own fork. Close it and open it again from your fork, as in the row above |
| Stage 1 has no inline finding, or no commit after `gitar fix` | Check the dashboard comment first: if it shows a review running, wait. Findings differ a little between runs. Still no inline finding or no commit after 10 minutes? Follow the shared screen and carry on to the next stage |
| Stage 2 shows no separate comment from the rule | Open **Files changed** and confirm both `.gitar/` files are in the pull request. Then follow the shared screen and carry on to Stage 3 |
| No Gitar comment after eight minutes | If the address bar starts with `github.com/sonar-samples/`, see the upstream row above. If the pull request is in your fork and the dashboard comment shows a review running, wait for it. If there's no Gitar comment at all, check that your fork is **Enabled** in Gitar, then comment `gitar review`. Still nothing after 15 minutes? Follow the shared screen |
| No `test` check on a pull request | Check the address bar first, as in the upstream row. If the pull request is in your fork, open the **Actions** tab, click **I understand my workflows, go ahead and enable them**, then close and reopen the pull request. A fresh `test` run can take 2 to 3 minutes to finish. If your organization has disabled Actions, fork into your personal account instead |
| You enabled Actions after opening your pull requests | Runs don't start retroactively. Close and reopen each pull request, and `test` starts within a few seconds |
| Stage 3 shows no CI analysis | Wait a minute after the red `test` check appears. Still nothing? Comment `gitar review` |
| Stage 3 command did nothing | If Gitar hasn't pushed a commit within 5 minutes, check that your comment says exactly `gitar auto-apply:on`, with no space after the colon. If it doesn't, post it again as a new comment, copied from this README. If it does, wait |
| Stage 3 shows **Merge pull request** while `test` is red | Don't click it. Your ruleset isn't active. Open **Settings > Rules > Rulesets**, open `require-tests`, set **Enforcement status** to **Active** (not **Evaluate**), and click **Save changes**. Check that it requires `test`. Still not right? Follow along on the shared screen |
| Stage 3 has no **Enable auto-merge** button | Check that **Allow auto-merge** is on in your fork's **Settings > General**, and that the address bar shows your fork |
| Stage 3 turned green before you turned on auto-merge, and shows **Merge pull request** | Gitar was faster than you. Open Gitar's commit first, then click **Merge pull request** on this pull request only (`stage-3`) |
| `test` is still red on Gitar's commit | Wait for Gitar's next commit. None after 10 minutes? Follow the shared screen. GitHub merges only when `test` is green |
| Stage 3 is armed but doesn't merge | No fix commit yet? Leave it armed. If `test` is green on Gitar's commit and nothing merges, check **Allow auto-merge** and that `require-tests` is **Active** (see the **Merge pull request** row above) and requires `test` |

## Take it further

- If you ran Stage 3 yourself, it merged into your fork's `main`, so a re-run starts from the changed `main`.
- To make the Stage 2 instruction and rule permanent, copy the `.gitar/` folder from the `stage-2` branch to `main` in your fork through a pull request. The instruction and rule then apply to every pull request. Add a rule of your own beside them.
- Gitar reads your coding agent's instruction files from the repo root: `AGENTS.md`, `CLAUDE.md`, `.cursorrules`, and files one level deep in `.cursor/rules/` and `.claude/rules/`. Add an `AGENTS.md` with one team rule, open a pull request, and watch the review apply it.
- Add a skill at `.gitar/skills/<name>/SKILL.md` with `name` and `description` frontmatter, then trigger it: `gitar run the <name> skill on this`. Gitar also reads skills from `.claude/skills/`, `.agents/skills/`, and `.github/skills/`.
- Connect Slack or Jira under **Settings > Integrations**.
- Other useful commands are `gitar review`, `gitar display:verbose`, and `gitar auto-apply:off`.
- Enterprise adds cross-repo and cross-PR analysis, among other things. See Gitar's docs for the full list.
