This page contains information for the SuperCollider project Wiki: structure, organization, formatting and style guidelines, etc.

<!-- TOC start (generated with https://github.com/derlin/bitdowntoc) -->

- [Duplicate Content](#duplicate-content)
- [Tone and brevity](#tone-and-brevity)
- [Section breaks](#section-breaks)
- [Tables of contents](#tables-of-contents)
   * [Anchoring back to the top](#anchoring-back-to-the-top)
- [Directory pages](#directory-pages)
- [The sidebar](#the-sidebar)
- [Works in Progress (WIP)](#works-in-progress-wip)

<!-- TOC end -->


# Duplicate content

- Avoid duplicate content! Link to other pages/sections whenever possible to reduce maintenance effort avoid information going stale. 
For example, instead of listing all the places where you might get in touch with developers, link to a Community page, #Developers section.


# Tone and brevity

Try to be *complete* and *concise* with the information you present. Provide full context, without assuming your readers’ prior knowledge of the context. 

There’s a *lot* of information in the wiki. Your readers are likely here for a specific reason and are in the middle of a mind-consuming task. The occasional joke is nice, but how will it land on the fifth read-through when you really just want to remind yourself of how to interactively rebase your commits?? This section has already gone on too long.


# Section breaks

- _Recommend:_ Put two newlines between sections (and subsections) for readability:
    
```markdown
...
So ends this section.
    

# Next Section

So begins the next section.
...
```
    
- _Recommend:_ If there is a one- or two-sentence overview at the start of the wiki, this goes ******before****** the table of contents.

# Tables of contents

*Please update the ToC when making changes to a wiki!*

Tables of content (ToCs) are encouraged on wiki pages with any more than 3 sections and extend beyond 3 screen lengths.

Use your judgement about the `depth` of the ToC, but a depth of `2` generally strikes a balance between useful and concise.

Tables of contents can be automatically generated with onlin tools like [bitdowntoc](https://derlin.github.io/bitdowntoc/) or command line tools like [gh-md-toc](https://github.com/ekalinin/github-markdown-toc.go) (broken as of 11-2023). The specific tool doesn’t matter, and editing manual is of course ok (but error prone).

Make sure the “Table of Contents” line is a level-4 header:

```markdown
#### Table of Contents
```

This saves space while still making it easy to anchor to with the `^Top` backlink.

Now that you’ve made a ToC, does the wiki hierarchy make sense? If not, revise the wiki!


## Anchoring back to the top

Once the wiki grows longer than two or three screen heights, it is useful to link back to the top, by anchoring to the ToC, with the text alias `^Top`:

```markdown
...
So ends this section.

[^Top](#table-of-contents)


# Next Section
...
```

Note two newlines are still kept after the previous section.


# Directory pages

Directory pages allow a multiplicity of wikis to be organized into a few broad categories. This also helps keep the sidebar slim and useable.

There are currently four categories: [[Contributing]], [[Developer Resources]], [[User Resources]], and [[Community]]. This may change in the future but the goal is to keep the number of directory pages low.

It’s OK to link to the same wiki from multiple Directory pages. For example “Reviewer Instructions” may be useful under both the “Developer Resources” Directory (devs are typically the Reviewers) and the “Contributing” Directory (Contributors may want to know how the review process for their PR).

The table of contents in the directory pages are exceptionally modified to use line breaks `<br>` instead of a bulleted list like on other wiki pages. This is stylized to visually differentiate it’s contents from the lists of pages in the subsections, which use the bulleted lists. Line breaks could alternatively be used on the list of linked pages, but html tags are prone to errors and aren’t part of the standard markdown syntax, and the ToC will be edited less frequently.

An example:

```markdown
#### Table of contents 

[General](#general) <br>
[For Contributors](#for-contributors) <br>
[Style Guidelines](#style-guidelines) <br>

### General
- [[The first general wiki]]
...
```


# The sidebar

The side bar links to the categorical Directory pages. *All* wiki pages should be linked to from at least one of these wiki [[Directory pages](https://www.notion.so/SC-Wiki-The-Wiki-Wiki-31245ffaebbf48a0bc1d5d4a34be0345?pvs=21)](https://www.notion.so/SC-Wiki-The-Wiki-Wiki-31245ffaebbf48a0bc1d5d4a34be0345?pvs=21).

Each Directory page linik is followed by a brief description of the kinds of wikis found therein.

*Historical note:* Previously, the sidebar contained a long but incomplete list of pages that became unwieldy over time and the categorization didn’t clearly communicate content or priority. This categorical directory is a more sparse approach which (hopefully) improves clarity and maintainability, at the expense of place your favorite wiki two clicks away instead of one.

Note that ***all*** pages in the SuperCollider wiki system are still viewable at once in the “Pages” toggle menu above the sidebar.

~~The sidebar should make all content accessible, but categorized well enough to make navigating convenient. The model for this is a level-1 header for broadest categories, with level-2 sub-categories nested within, constructed with a dropdown list.~~

~~Common pages should be under the level-1 header, while less common pages can be grouped in categorized drop-downs. We should strive to have no more than about 3 pages visible under a level-1 header (the rest are hidden in level-2 drop-downs).~~

- ~~If headers are used in the sidebar show up in the Table of Contents when using `gh-markdown-toc`, remove those headers from the ToC!~~


# Works in Progress (WIP)

When publishing a wiki, it should be minimally viable. Avoid the [WIP] tag in the title, or a one-liner at the top saying “this is a work in progress”. 

Wikis are living documents—works-in-progress by nature. “WIP wikis” have a tendency to stay a WIP for *years.* This discourages people from trusting and consulting them or even contributing  to them under the assumption that they may be interfering with someone else’s effort to bring it to a “released” state.

If you’re drafting a wiki and want to make it public for feedback, you can host it on your fork of the SC repo and link to it on the forums for feedback.

If you’d like to collaboratively bring it to a minimally viable state on the main SC wiki (so others have write access), describe at the top what active process is underway to bring it out of the WIP state ASAP. The sooner its out of the WIP, the sooner it can be trusted, encourage discussion, and grow with help from others.

Don’t let the perfect be the enemy of the useful—it’s better to mark specific ********sections******** as works in progress, rather than an entire wiki. Even if the wiki is incomplete (within reason), there’s probably still some useful information there!