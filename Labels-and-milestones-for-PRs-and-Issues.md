_[Draft Note: was previously in Reviewer Instructions, now to be linked from there]_

Issues and Pull Requests are categorized using a system of [labels](https://github.com/supercollider/supercollider/labels?page=1&sort=name-asc), and the release version that they are targeted for resolution or merging is set by their [milestones](https://github.com/supercollider/supercollider/milestones).

<!-- TOC start (generated with https://github.com/derlin/bitdowntoc) -->

#### Table of contents

- [Labels](#labels)
- [Milestones](#milestones)

<!-- TOC end -->


## Labels

Required labels for both Issues _and_ PRs are _either_

- `comp: x` indicates the affected **comp**onent of SuperCollider, _or_
- `env: y` if the issue or PR affects one **env**ironment (SCIDE, Emacs, etc.) in particular

Further required labels for Issues are _either_

- `bug` indicates … a bug, _or_
- `enhancement` indicates a feature request

We do not yet have specific rules or practices around other labels, but other common tags are

- `os: z` if the Issue or PR affects one operating system in particular
- `good first issue` indicates issues that are clear in scope and would be a good place for an interested contributor to start

Feel free to offer suggestions on how we can use existing or new labels more effectively.

If you see an unlabeled issue or PR, please take the time to add a label!


## Milestones

We use four tags to keep track of issues:

- Next patch (example: `3.12.1`)
- Some patch (example: `3.12.x`)
- Next minor (example: `3.13`)
- Some minor (example: `3.x`)

Patch-milestoned Issues will require bug fixes.

"Next” patch/minor milestones mark those issues that we've decided *must* be addressed before the next respective release. They're either the most painful bugs or most requested features.

Minor-milestoned Issues are things like new features and major changes that are better left for a minor release.

An example: 

When `3.13` is released, we would move all `3.12.x`-milestoned Issues to `3.13.x`, then collectively decide which issues ought to move from `3.x` to `3.14` and from `3.13.x` to `3.13.1`.

[^Top](#table-of-contents)