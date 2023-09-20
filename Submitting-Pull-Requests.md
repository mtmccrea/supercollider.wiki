__**NOTE: THIS WILL BE REMOVED. This was first attempt at organizing SC's Pull Requests related info, targeted at PR authors.
It's going to be removed, because the revised wiki Creating Pull Requests (currently on Notion) will cover most of this (and the rest should move elsewhere).

### Table of Contents

* [Purpose and motivation](#purpose-and-motivation)
  * [Guidelines for pull request authors](#guidelines-for-pull-request-authors)
* [Naming and describing your PR](#naming-and-describing-your-pr)
* [Managing your commit history](#managing-your-commit-history)
* [How your PR moves from develop to release 3\.x\.x](#how-your-pr-moves-from-develop-to-release-3xx)
* [The release cycle and version numbers](#the-release-cycle-and-version-numbers)
* [Turnaround time for merging PRs, and incrementing versions](#turnaround-time-for-merging-prs-and-incrementing-versions)
* [Your PR's Milestone tags](#your-prs-milestone-tags)
* [Scope of your PR's changes and how it fits into SC's versioning](#scope-of-your-prs-changes-and-how-it-fits-into-scs-versioning)
* [Channels of communication](#channels-of-communication)
* [A note about sc3\-plugins](#a-note-about-sc3-plugins)

<!-- ToC Created by gh-md-toc: https://github.com/ekalinin/github-markdown-toc.go -->


## Purpose and motivation
First and foremost, thank you for your time and enthusiasm you've put into the SuperCollider project! We're glad you're here and are excited to be building SC together.

_This document is intended to provide instructions for Pull Request authors, as well as contextual information around the review process and merge/release timelines._

While this is intended primarily for _authors_ of PRs, we encourage you to familiarize yourself with the [Reviewers' instructions and guidelines](https://github.com/supercollider/supercollider/wiki/%5BWIP%5D-Reviewer-instructions) so you know the roles and responsibilities of the Reviewers.


### Guidelines for pull request authors
[This should be consolidated into a quick overview checklist, linking to more detailed descriptions following]

- [x] **A good title and description in GitHub.**
Code review is a drag. If you want your work reviewed and discussed in a timely manner, it's really important that you make things as painless and clear as possible for anyone who reviews your work. Even if your PR builds on prior discussions, you should recap for people who haven't been following along.

- [x] **Make a clean commit history.**

- [x] **Documentation.** 
New features and behavior changes should be accompanied with documentation.

- [x] **Unit tests.**

#### Other tips

**Open PRs when they are truly ready for review.** 
The list of open PRs is intended to be the SC "workspace," the list of patches that are currently being worked on and discussed. Cluttering it with incomplete work makes the pull requests page overwhelming to assess for Reviewers and authors!

**Break a large project into bite-sized chunks.**
Several small PRs will get merged much faster than one big one.

## Naming and describing your PR

#### Naming
...

#### Description: purpose and motivation
...

#### The PR template and other helpful information
...

#### Commit messages
Preferred prefix tags in the summary line...
Summary line...
Description...


## Managing your commit history
[[clean, squashed when necessary, etc.]]

[[rebasing if it has lagged behind 'develop']]


## How your PR fits into the release cycle

See [[Releasing]] for detailed information on how SC milestones and versions are managed.

...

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

## Scope of your PR's changes and how it fits into SC's versioning

[SuperCollider uses semantic versioning...]

[Define specifically "API change"]

## Channels of communication
[links to be added]
- GitHub
- developer list
- Slack
- telegram
- dev meetings
- users list

**Contributors who want a say in project decisions are expected to follow at least the sc-dev list and GitHub.** 

We make a point of not finalizing any important/controversial decisions on Slack or in the developer meetings, since not everyone is comfortable using those and people are in different time zones. 

We strive to upholding civility and ensuring psychological/emotional safety in the SC community.
[Links to code of conduct.]

## A note about `sc3-plugins`
_Note: new additions to the `sc3-plugins` project is currently suspended, pending a revision of third-party plugin distribution._

The **merge process** described above is slightly different for the [sc3-plugins project](https://github.com/supercollider/sc3-plugins). There is no `develop` branch, `master` serves the role of a development branch. That is to say that versions are branched off of `master` for releases. For example, at some point we go into release mode for `3.13` by creating a `3.13` branch off `master`, so that branch will automatically have any previously merged PRs embedded in it, so no cherry-picking is necessary.

The plugin **release cycle** of `3.x` versions is strictly simultaneous with that of core SuperCollider versions. The reasons are not because of any development cycle of `sc3-plugins`, but because it's confusing for users if they're out of sync! So we can simply declare that 3.14 supercollider works with 3.14 plugins, and so forth.