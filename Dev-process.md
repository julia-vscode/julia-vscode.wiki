DRAFT - for discussion

This document describes the dev process we use for the VS Code extension.

## PRs

We never rebase PRs, but instead regularly merge `master` into PR branches to keep them up to date.

PRs can only be merged when they are completely done because we work in a continuous delivery mode, i.e. anything on `master` might be shipped at any time (we typically ship a new version every few days).

For larger feature PRs/branches, we use additional PRs against the feature branch.

The author of a PR should mark the PR as `Draft` while they are working on it. Once the PR is completely finished from the authors point of view, the `Draft` status can be removed. The author should anticipate that the PR might be merged at any point by someone if the `Draft` label is removed.

We normally require at least one review from the core for a PR to be merged. The author of the PR should select reviewers when the PR is transitioned from the `Draft` stage. The author can either select the `core` team for the review (i.e. anyone can review) or a specific person, if specific expertise is required.

If someone else gets added as a reviewer, we will _not_ merge the PR until that person has also submitted a review. So our policy is that everyone who is listed as a reviewer _must_ have approved a PR. So if someone from the core sees a new PR that they want to review before it gets merged, an easy way to signal that is to just request a review from yourself for that PR, that will block merging until you have reviewed the PR.

I'M NOT SURE ABOUT THE FOLLOWING: All PRs are merged by the current release coordinator, no one else merges PRs. The reason is that the release coordinator has an overview of what builds are under testing in the insider channel, whether it is a good time to put something onto `master` or to wait a few hours etc. The criteria that the release coordinator uses are a) a PR is not in `Draft` mode, b) everyone who is listed as a reviewer has approved the PR, c) tests have passed. If those three criteria are met, the release coordinator can merge at any time.

We merge bug fixes, internal refactorings and small improvements continuously and ship them continuously. For new user-facing features we hold them and ship them in new minor versions. The criterion here is whether the feature should get a mention in our announcement posts on the forum and in the changelog. We will _not_ merge such minor version PRs when they are ready, instead we will hold them until we collectively decide to do a new minor release. At that point, the release coordinator will merge all pending PRs that are ready and need a minor version increase to ship in one go, and then we release a new minor release with an announcement.

We use the following milestones for PRs:
- Next patch release (this will be labeled e.g. v0.15.x): these are PRs that can go out at any point with the next patch release of the extension. PRs that are labeled with this milestone are merged continuously by the release coordinator.
- Next minor release (this will be labeled e.g. v0.16.0): these are user facing features. We will hold off merging them until we decide to do a minor release.
- Triage: these are explorations that won't be merged until they are assigned to a different milestone.

In the repos of our Julia packages, we use milestones that are labeled directly as "Next patch release" and "Next minor release" so that we don't have to create too many milestones too often.

In terms of labels, every PR needs to have either a `Bug` or `Enhancement` label. Other labels can be added but are not required.

We use a label "Showstopper" if we have a PR that fixes a bug that affects a significant fraction of the user base and needs to go out as quickly as possible. We will use them very rarely. If we do have such a PR, all merging of PRs for anything else is blocked until we have shipped a new version to everyone that includes this bug fix PR.

We assign each PR to the person responsible for this PR, i.e. the person assigned is "on the hook" for following up etc. For PRs that are submitted by non core members, we assign a core team member to shepherd the PR through our process.

When core team members open a PR, they should assign all labels and milestones. When a non-core contributor opens a PR, the first core person to handle the PR should assign _all_ labels and milestones that are needed.

## Issues

TBD