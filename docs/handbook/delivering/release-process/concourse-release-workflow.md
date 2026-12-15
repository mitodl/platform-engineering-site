# Concourse Release Workflow

This is the release workflow that replaces Doof. An app on it is released from
Slack with `/doof`, verified through a GitHub issue checklist, and promoted to
production by closing that issue once every box is checked (or the checklist
is overridden for an urgent release). There is no `release-candidate` branch and no `release` branch: the same image that ran in
QA is the image that runs in production, and the release is identified by a
calendar version tag.

Apps still on the legacy workflow are described in
[Webapp release process](webapp-release-process.md). Doof drives those until
they are migrated.

## Which workflow is my app on?

One field in `src/bridge/settings/apps.py` in `ol-infrastructure`
(`AppRegistration.release_resource_workflow`) decides this, and both the
Concourse pipeline generator and the release bot read it. That file is the
authoritative answer for any app.

If you run a `/doof` release command against an app that has not been migrated,
the bot refuses and says so. That refusal is deliberate: the jobs and artifacts
every command reaches for only exist in the new pipeline shape, so without it
the mutating commands would 404 in Concourse and the read-only ones would answer
confidently with the wrong version and the entire commit history.

## The shape of a release

```mermaid
sequenceDiagram
  actor eng as Engineers
  participant main as main branch
  participant cc as Concourse
  participant gh as GitHub
  participant bot as Release bot
  participant qa as QA/RC
  participant prod as Production

  loop day to day
    eng->>main: Merge pull requests
    main->>cc: CI image build
    cc->>qa: Deploy to CI
  end

  Note over eng,bot: /doof release APP
  bot->>cc: Trigger the release build
  cc->>cc: Compute next version YYYY.M.D.N
  cc->>gh: Cut the release branch, tag pre-bump HEAD
  cc->>cc: Build image tagged with the version
  cc->>qa: Deploy that image to QA
  cc->>gh: Open release issue with per-author checklist
  cc->>gh: Record RC Deployment
  eng->>qa: Verify your changes
  eng->>gh: Check your boxes
  bot->>gh: Poll the checklist
  bot-->>eng: Post "ready to promote" in Slack
  Note over eng,bot: Promote (button, /doof promote, or close the issue)
  gh->>cc: Closed release issue triggers production
  cc->>prod: Deploy the same image
  cc->>gh: Record Production Deployment
  cc->>main: Merge the release branch back, delete it
```

Closing the release issue _is_ the promotion gate. The Slack button and
`/doof promote` are two ways of closing it; closing it by hand in GitHub works
just as well. Whichever way it's closed, Production refuses a release issue
that still has an unchecked box, unless the checklist was overridden; see
[Unchecked boxes and urgent releases](#unchecked-boxes-and-urgent-releases).

## Versions

Versions are calendar versions of the form `YYYY.M.D.N`, for example
`2026.9.3.1`: the first release on a day is `.1` and the counter resets the
next day. The month and day are _not_ zero padded, because `uv` and PEP 440
reject leading zeros.

The version tag is planted on the commit the release was cut from, before the
version bump. `action: finish` then lands two more commits on the default
branch, `Release <version>` and `Merge releases/<version>`. Both are excluded
from commit counts, checklists and changelog entries, so a finished release does
not propose its own bookkeeping as the next release's contents.

## Commands

All of these are subcommands of one slash command. Type it at the start of
the Slack message: Slack only runs a slash command that comes first, and posts
anything else as plain text that the bot never sees. Results post visibly to the
channel. A refused or mistyped command replies only to you, so nobody else in
the channel sees why nothing happened.

| Command | What it does |
| --- | --- |
| `/doof release <app>` | Cuts a release: next version, release branch and tag, image build, QA deploy, release issue. Refuses if a release is already in flight; see below. |
| `/doof release <app> supersede <version>` | Confirms discarding the in-flight release `<version>` and cuts a new one. |
| `/doof hotfix <app> <sha>` | Cuts what production runs plus one commit. See below. |
| `/doof preview <app>` | Shows what the next release would contain. Changes nothing. |
| `/doof release-notes <app>` | Lists the unreleased commits. |
| `/doof release-status [app]` | Reports release issue status, for one app or all of them. |
| `/doof wait-for-checkboxes <app>` | Watches a checklist and reports each author as they finish. |
| `/doof promote <app>` | Closes the release issue, which triggers the production deploy. Refuses while any box is unchecked, and names who still has to check theirs. |
| `/doof promote <app> override <reason>` | Promotes even with boxes unchecked, for an urgent release. See below. |
| `/doof abandon <app>` | Tears down an in-flight release (branch and tag) and cancels a pending hotfix request. |
| `/doof publish <library> [package]` | Triggers the library's Concourse publish job, to PyPI or npm. A monorepo library needs the package named. With no argument it lists the libraries. |
| `/doof version [app]` | Shows what RC and Production are running. |
| `/doof uptime` | Checks the bot is alive and its pollers are running. |
| `/doof help` | Lists the commands. |

## Verifying a release candidate

The release issue body is a task list grouped by author, generated from the
commits in the release. Verify your own changes in QA and check your boxes. When
every box is checked the bot posts a "ready to promote" message with a button
into the app's Slack channel, mentioning whoever ran `/doof release`.

Three things about that flow are worth knowing.

- The checklist itself mentions nobody: the authors in it are commit email
  addresses written into a GitHub issue.
- Authors get @-mentioned in Slack, by resolving those emails through Slack's
  user lookup, in two places. The "deployed to RC" announcement ends with
  `Still waiting on:` and names each author who still has an unchecked item
  (once each, however many items they have). `/doof wait-for-checkboxes <app>`
  does the same while it watches the checklist. An author with no Slack match is
  shown by name instead.
- The `promote-ready` label the bot applies is bookkeeping to stop the
  notification repeating, not a gate signal.

## Unchecked boxes and urgent releases

Production deploys a release only when every box on its release issue is
checked. The check-off is where a person confirms each change works in QA
before it ships, so nothing that closes the issue skips it:

- `/doof promote <app>` refuses while any box is unchecked. The reply is
  visible only to you, says how many boxes are unchecked and names the authors
  who still have boxes to check. The issue stays open.
- The Slack promote button checks again when clicked. If a box was unchecked
  after the button was posted, it refuses and stays clickable.
- An issue closed by hand with an unchecked box is refused by the Production
  job: nothing is deployed and the Production build fails. The issue is
  normally labelled `ops:refused` and the bot posts the refusal in Slack, but
  that message gives the more common cause (QA has moved past what the issue
  approved), so check the issue's boxes too.

A refused issue stays refused, and checking the boxes after the close doesn't
reliably help: for an app release, Production reads the checklist the issue was
closed with. Re-run the app's QA job to post a new release issue, check its
boxes, and promote that one. Closing through `/doof promote` avoids this,
because it refuses before anything is closed.

An issue with no checklist, such as a release with only infrastructure
changes, isn't affected.

### Overriding the checklist

For a hotfix or an urgent patch that can't wait for every author, run:

```text
/doof promote <app> override <reason>
```

This comments on the release issue with who overrode it, the reason and the
boxes still unchecked, adds the `ops:skip-checklist` label, closes the issue,
and posts the override to the app's Slack channel. If the label can't be added,
nothing is closed or announced, and the comment is normally removed again.

To override while closing by hand in GitHub, add the `ops:skip-checklist` label
first, then close the issue. Adding labels needs triage access to the repo, so
people outside the team can't apply it to these public repos. The bot creates
the label the first time the command is used in a repo; until then, creating
it needs write access. A hand-applied override isn't announced in Slack and
records no reason, so prefer the command.

## Hotfixes

A hotfix is _production plus one commit_, not the default branch plus one
commit. The default branch usually carries unreleased work, so cherry-picking
onto its HEAD would either ship everything unreleased or fail on an empty
cherry-pick.

`/doof hotfix <app> <sha>` pushes a `hotfix/<full sha>` tag to the repo, which is
how the SHA reaches a Concourse job (triggering a job carries no parameters).
The next release check sees that tag and hands the build a hotfix instead of a
normal release. The tag is deleted as soon as the cut starts, whether or not it
succeeds, so a failed request cannot turn a later release into a hotfix.

It refuses, rather than guessing, when:

- another release is in flight (promote or abandon it first),
- GitHub cannot confirm that the last release actually deployed to production,
- the commit is already contained in production.

While a hotfix request is pending, `/doof release` refuses, because a release cut
at that moment would cut the hotfix instead. `/doof preview` reports the pending
hotfix rather than a preview, so the two do not contradict each other.

## In-flight releases, superseding, and abandoning

A release is "in flight" when its `releases/<version>` branch still exists on
the remote, which means it was cut but never finished. That is a statement about
git, not about deployment: a release whose production deploy succeeded but whose
merge-back failed is still in flight by this definition.

Like Doof, `/doof release` will not quietly start a second release. With one in
flight it refuses, privately to you, names the in-flight release, and prints the
choices:

- `/doof release <app> supersede <version>` discards it and cuts a new one.
- `/doof release-status <app>` shows where it stands.
- `/doof abandon <app>` discards it without starting another.

Superseding deletes the old release branch, and its tag with it if that release
never reached production. A release that did reach production keeps its tag,
because the tag is the only thing tying what production runs back to a commit.
The confirmation has to name the version, so it cannot discard a release that was
cut after you read the warning. `supersede` is a plain word rather than a
`--flag` because Slack clients can rewrite a leading `--`, and a misspelled or
extra word is refused rather than read as a plain release.

The bot also refuses while a `build-<app>-release-image` build is pending or
running, confirmation or not: the branch only appears once that build reaches the
cut step, so a second release started now would supersede whatever the first one
cuts. If that build is stuck pending (a paused pipeline, no workers), abort it in
Concourse. And if the bot cannot tell whether a release is in flight or a build
is running, because a lookup failed, it refuses rather than guess.

Superseding exists because pinning to the in-flight version froze the resource
indefinitely after a single failed merge-back. Doof refused a second release
outright; this keeps the escape hatch but makes it a deliberate act.

`/doof abandon <app>` deletes the in-flight release's branch and tag and cancels
any pending hotfix request. Use it when a release was cut and must not ship.

## What is actually running in production

A closed release issue means _promotion was authorized_, not that production is
running that version. What production is running is recorded as a GitHub
Deployment on the `Production` environment of the app's repo, and that Deployments
record, not the issue, is the source of truth for what is live. The bot posts a
message when an RC or Production deployment reaches success.

When the production deploy succeeds, the pipeline also comments on the closed
release issue with the Production Deployment and a link to the environment's
deployment history, so a closed issue is not misread as "shipped". The comment is
a pointer only: if posting it fails, the pipeline warns and carries on to the
merge-back.

## Differences from Doof worth knowing

- Invocation changed. Doof was `@doof <command>` in a channel bound to a project.
  This bot is `/doof <subcommand> <app>` from anywhere, with the app named.
- `preview` and `abandon` are new. `hotfix` was rebuilt on the new machinery.
- Doof's `hash`, `what needs review` and `start new releases` have no equivalent
  yet.
- Doof narrated the whole lifecycle in Slack. This bot posts a ready-to-promote
  message, RC and production deployment milestones, and a nag when a release has
  sat cut-but-unfinished for 24 hours. Rollout narration comes from kubewatch,
  routed by the `ol.mit.edu/slack-channel` pod label rather than by the release.
- The release PR state labels Doof maintained (`WAITING_FOR_CHECKBOXES` and the
  rest) are gone, and nothing replaces them as a label. The release issue carries
  only `release` and `promote-ready`; the Production Deployment comment on the
  closed issue and the Deployments record say what is live.
- Starting a release while one is in flight still needs a deliberate step, as it
  did with Doof, but the step is `supersede <version>` rather than closing the
  old release first.

## When something looks stuck

- A command did nothing. Check it was the first thing in the message; if
  anything came before it, Slack posted it as text. If it was first, the bot may
  have refused it with a reply only you can see.
- The release job binds a version when the build is scheduled, so a build
  triggered without a fresh resource check reuses the previous version. The bot
  always forces that check and refuses to trigger if it fails; if you trigger
  `build-<app>-release-image` by hand in Concourse, check the `<app>-release`
  resource first.
- A release cut but not finished for more than 24 hours gets a Slack nag. Read it
  as a real signal: it usually means the merge-back failed.
- The production deploy waits on the `<app>-release-gate` resource noticing the
  closed issue. `/doof promote` and the Slack button force that check; closing
  the issue by hand leaves the deploy waiting for the resource's normal poll.

For how the machinery underneath works, see
[Release workflow machinery](../../../platform_services/ci_cd/release_workflow_machinery.md).
