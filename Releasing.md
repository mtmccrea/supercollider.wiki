###Table of Contents

* [How a PR moves from develop to release 3\.x\.x](#how-a-pr-moves-from-develop-to-release-3xx)
* [The release cycle and version numbers](#the-release-cycle-and-version-numbers)
* [Turnaround time for merging PRs, and incrementing versions](#turnaround-time-for-merging-prs-and-incrementing-versions)
* [Your PR's Milestone tags](#your-prs-milestone-tags)

<!-- Created by [gh-md-toc](https://github.com/ekalinin/github-markdown-toc.go) -->

## How a PR moves from `develop` to release `3.x.x`

Your PR will be cherry-picked (or, more commonly, rebased) from `develop` onto a release branch, `3.x.x`, according to the nature of the changes introduced and where we are in the release cycle.

As someone who contributes pull requests, you don't necessarily need to do the cherrypicking. The release manager or other Trusted Reviewer will often step up to do this. 

If you think something should be cherrypicked but hasn't, you're free to ping them. If you have familiarized yourself with the process, it's also OK for you to do it yourself.


## The release cycle and version numbers

A month or so before the beta release, the release manager branches off `develop` to create a new branch named after the release, say `3.13`. Uncontroversial bug fixes are merged into the `3.13` branch for further testing as a release candidate. This ensures that those changes already slated for the `3.13` release are sandboxed and given a grace period to ensure stability of those features. As issues are discovered in this period, patches need to be made.

This causes the `3.13` and `develop` branches to diverge, so any fixes added to the `3.13` branch are periodically be merged back into `develop` to keep `develop` up to date. **Note:** prereleases are not merged back into `master`! `master` is stable!

After a release branch is created, any new PRs reviewed and merged into the `develop` branch. They will be assigned milestone tags that designate which future release they are slated for.


#### For each **beta release**:

- In the `3.13` branch, the version is bumped from 3.13dev to 3.13.0-beta1 (or from 3.13.0-beta1 to 3.13.0-beta2, etc.), and the release is tagged accordingly.
- The changelog is updated, along with the "New in 3.13" help file.
- A release is created on the GitHub release page with builds for macOS, Linux, and Windows.
- The same is done for `sc3-plugins`.
- Announcements go out to the mailing list, Facebook, etc.


#### For the **release proper**:

- In the `3.13` branch, bump up the version in `SCVersion.txt` to 3.13.0.
- Copy the changelog again and convert it to schelp if there were any new changes.
- Update the release history in `README.md`.
- `3.13` is merged into `master`.
- The release is tagged in git as "Version-3.13.0". _Unlike the pre-releases, the branch is `master`._
- `master` I merged into `develop`.
- A release is created on the GitHub release page with builds for macOS, Linux, and Windows.
- The same is done for `sc3-plugins`, even if `sc3-plugins` is unchanged, to indicate parity between compatible version numbers of two projects through their version numbers.
- Updates are made to the website download page, [the Wikipedia page](https://en.wikipedia.org/wiki/SuperCollider).
- Announcements are made everywhere: sc-users, sc-dev, Slack, Discourse, Facebook. (Reddit?) Celebrations, bake a cake.

#### For **patch releases**:
- The process is the same as the release proper. We keep the `3.13` branch for all the `3.13.x` releases.

## Turnaround time for merging PRs, and incrementing versions
The PR process is variable depending on a number of issues: the size and complexity of the proposed change, Reviewer availability, responsiveness of the author, to name a few. We recognize that everyone's time is valuable and we make best efforts to move the project forward!

If you find that your PR has been sitting in waiting for a long time, your PR hasn't been intentionally ignored! Feel free to ping the PR Conversation to draw attention back to your PR.  **You're an active part of the process!** Reviewers' availability fluctuates. There are also guidelines for Reviewers to assist in keeping review moving forward. For example, if a Reviewer becomes unavailable to follow through with your PR, another may be assigned to it to see it through.

#### That said, is there a **rough time estimate** on when versions increment? 

Ideally we aim for **3-4 months** though it usually it extends to **6+ months**. The timing of `3.x` release is dependent on the amount of work that gets done -- at least one big new feature per `3.x` release. If the releases are too quick then it's overwhelming for users, if they're too slow then we lose development momentum.

## Your PR's Milestone tags

The Reviewer will assign a release milestone to your PR, which determines where in the release cycle your changes will be merged into the main distribution.

Milestones help to prioritize your PR as well as identify where it fits most appropriately in the release cycle, given the scope of the change and how it relates other changes already positioned in the release cycle.

[[link/discription to semantic versioning below]]