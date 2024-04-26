Have an idea of something you’d like to contribute to SC, but don’t know how to use git? This tutorial will walk you through the steps of cloning the SC source code, making a change to it, and submitting that change as a Pull Request for review for inclusion in your favorite music making application, SuperCollider.

We’ll use GitHub Desktop so you won’t need to use git directly, or the command line, at all. But you’ll learn the basic git workflow which might be helpful for learning git later.

<!-- TOC start (generated with https://github.com/derlin/bitdowntoc) -->

- [Preliminary steps](#preliminary-steps)
- [What is going to happen](#what-is-going-to-happen)
- [Get your own copy of SC](#get-your-own-copy-of-sc)
   * [Fork: copying the public repo to your GitHub account](#fork-copying-the-public-repo-to-your-github-account)
   * [Clone: Get your local copy of SC to edit](#clone-get-your-local-copy-of-sc-to-edit)
- [Making Changes](#making-changes)
   * [Create your feature branch](#create-your-feature-branch)
   * [Setting up the Help system for testing](#setting-up-the-help-system-for-testing)
   * [Making changes](#making-changes-1)
- [Saving your changes locally and remotely](#saving-your-changes-locally-and-remotely)
   * [Commit: save your changes](#commit-save-your-changes)
   * [Push: upload your changes to your GitHub origin repo](#push-upload-your-changes-to-your-github-origin-repo)
   * [Making more changes](#making-more-changes)
      + [A more advanced tip: squashing commits](#a-more-advanced-tip-squashing-commits)
      + [Force-pushing after changing branch history](#force-pushing-after-changing-branch-history)
      + [More advanced tips: amending, undoing, reordering, or returning to previous commits](#more-advanced-tips-amending-undoing-reordering-or-returning-to-previous-commits)
- [Submitting your changes in a Pull Request](#submitting-your-changes-in-a-pull-request)
   * [Make sure your branch is up to date](#make-sure-your-branch-is-up-to-date)
   * [Submit your pull request](#submit-your-pull-request)
      + [Create the Pull Request](#create-the-pull-request)
      + [The Pull Request template](#the-pull-request-template)
   * [The Review process](#the-review-process)
- [Other types of changes, workflows, and resources](#other-types-of-changes-workflows-and-resources)

<!-- TOC end -->


<!----------------- PRELIMINARY STEPS ------------------>
# Preliminary steps

1. The SuperCollider source code lives on GitHub, so in order to author a change [you’ll need a GitHub account](https://docs.github.com/en/get-started/start-your-journey/creating-an-account-on-github).
2. You’ll need the [GitHub Desktop](https://desktop.github.com/) application. This is your graphical interface to source code control with git.
    1. Open GitHub Desktop and sign into your GitHub account within the app—you’ll either be prompted to log into GitHub when first opening the app, or you can log in from the menu bar **GitHub Desktop → Settings**.


<!----------------- WHAT'S GOING TO HAPPEN ------------------>
# What is going to happen

Here’s an overview of what’s going to happen in this tutorial. You’re going to:

1. Create a copy of the SuperCollider repository (“repo”) over to your GitHub account. 
    
    The public repo is called the *upstream* repo and your copy on GitHub is called the *origin* repo.
    
2. Copy (“clone”) your origin repo from GitHub to your local computer—this is your *local* repo.
3. Create a feature “branch” in your local repo—a new unique history of work to be built on top of the repo’s previous history.
4. Change files in the repo locally.
5. Save ("commit") those changes locally, storing them in your branch history.
6. Upload ("push") your local feature branch and its commits to your *origin* repo so that your local changes are also reflected in your *origin* repo.
7. Open a "Pull Request" (PR) asking for the new work in your feature branch to be reviewed and possibly “merged” from your *origin* repo into the public *upstream* repo.


<!----------------- GET YOUR fork OF SC ------------------>
# Get your own copy of SC

Once you have your GitHub account set up, head over to the [Supercollider repository](https://github.com/supercollider/supercollider).


<!----------------- FORK: COPYT THE PUBLIC REPO TO YOUR ACCOUNT ------------------>
## Fork: copying the public repo to your GitHub account

- You’ll create a *fork*, or copy, of the repository to store in your own GitHub account. The public SC repo is the *upstream* repo. Your fork will be your *origin* repo.  
- Click the **Fork** button at the top right.

<p align="center">
<img width="800" alt="Fork from the SuperCollider GitHub repository page" src="https://github.com/mtmccrea/supercollider/assets/923342/3f1f4677-cb9d-4b4e-bc62-bcb6bb9eb540">
</p>

- When prompted to create a fork, choose an owner (in case you have multiple options), and feel free to just leave all the rest of the defaults.

<p align="center">
<img width="800" alt="Create a new fork" 
src="https://github.com/mtmccrea/supercollider/assets/923342/9b03bc03-6dae-4158-a803-e8ddf24e5753">
</p>

<details>
<summary> &emsp; &emsp; More options and details</summary>
<br><br>
&emsp; &emsp; You could give your fork of SC a unique name, which can be helpful to easily spot *your* version at-a-glance in the future. For example, if Aphex Twin were forking SC, they may call their copy <i>supercollider-at</i>.
<br><br>
&emsp; &emsp; Another option, indicated by the bottom check box, is to copy only the `develop` branch. Deselecting this will copy *all* branches from the upstream repository (there are many).
<br><br>
&emsp; &emsp; How do I know if I need more than the `develop` branch?
<br><br>
&emsp; &emsp; Any future changes you make will be on a new branch that you create in your fork (copy) of SC. That new branch will (nearly) always stem from, and be submitted back to, the `develop` branch. So it’s ok to just copy  the `develop` branch for now. You can always get the other branches later.
<br><br>
&emsp; &emsp; But if you expect to get more involved with SC than making just a couple of changes from time to time, it will make sense to deselect this checkbox and get all the branches. E.g. for longer-term projects it can be useful to compare your changes to other branches, namely `main`, which reflects the current SuperCollider release in circulation.
<br><br>
</details>

- Click **Create Fork**.

After creating your fork of supercollider, you’ll be taken to the _origin_ repository on your GitHub account. Note the url: github.com/`yourGitHubUsername`/supercollider.

<p align="center">
<img align="center" width="800" alt="You have your very own SC on GitHub" src="https://github.com/mtmccrea/supercollider/assets/923342/bfff1a95-52eb-44e9-bedd-14de115e953d">
</p>

Congratulations, you have your very own SuperCollider 😊


<!----------------- CLONE: GET YOUR LOCAL COPY ------------------>
## Clone: Get your local copy of SC to edit

Your fork of SC is stored in your GitHub account. To make changes to the code you’ll need a *local* copy on your computer. There are two ways to do this:

1. Clone (download) directly from [GitHub.com](http://github.com/).
    - On the GitHub page of your SC fork, click the **Code** button and you’ll see an option to *Open with GitHub Desktop*.

<p align="center">
<img width="800" alt="Clone from GitHub straight to GitHub Desktop" src="https://github.com/mtmccrea/supercollider/assets/923342/8d4504db-d126-4cd0-9552-135586705a51">
</p>

- This will take you to the GitHub Desktop app and prompt you to clone the repository. 
        
2. Clone it from within the GitHub Desktop app. 
    - In the app, click **File → Clone Repository…** You’ll be prompted with the dialogue to choose a repository to clone…
    - Enter the URL of your origin repo. (This is already filled in if you cloned directly from GitHub.)
      - You can type it in, or copy from your GitHub repository webpage by clicking the **Code** button and copying the URL to the clipboard.
      - Alternatively, in the Clone a Repository dialogue, you can select the GitHub.com tab to have it automagically scan for repositories in your GitHub account.
    - Finally, choose a **Local Path** where you’d like to store the *local* copy of the repository. 

<p align="center">
<img width="583" alt="Screenshot 2024-04-16 at 22 26 54" src="https://github.com/mtmccrea/supercollider/assets/923342/3c32fbaa-c16d-4af1-932b-3f6cbe953ef1">
</p>

<details>
<summary> &emsp; &emsp; Considerations</summary>
<br>
&emsp; You might already have, or want to create, a directory in your home or documents folder where you keep source code, like <i>/src</i> or <i>/dev</i>, etc.
<br><br>
&emsp; It's best to choose a place you want to keep SC for a while 🏖️. We won’t be building the SuperCollider app in this tutorial (it's unnecessary when just modifying Help files) but you may want to make future changes that require building the app. When you do, lots of build files will be generated that may refer to this Local Path. So if you move this directory later, you may have to re-initialize the build process. 
<br>
</details>

- Click **Clone**.

  - You may be prompted whether you want your local repository to be configured to contribute to the *upstream* project. Agreeing to this will make your future pull requests a bit more streamlined.

With SuperCollider freshly cloned, you’ll see something like this:

<p align="center">
<img width="800" alt="GitHub Desktop shows your cloned repository with no local changes" src="https://github.com/mtmccrea/supercollider/assets/923342/c4baf9cd-7524-46e0-9769-6f892412e03d">
</p>

Everything went ok? 🤞

SuperCollider’s DNA is now _in your computer_.


<!----------------- MAKING CHANGES ------------------>
# Making Changes

Getting close! A quick review of all these repo copies you've interacted with:

- A remote *upstream* repository: the public version of SC on GitHub, which is where you eventually want your changes to be merged.
- A remote *origin* repository: the forked **copy of the *upstream* repo that you have in **your GitHub account.
- A *local* repository: the local copy of your *origin* repo, cloned onto your computer. This is where the work happens.


<!----------------- CREATE YOUR FEATURE BRANCH ------------------>
## Create your feature branch

1. Note the **Current Branch** dropdown menu—it should say `develop.` If it says anything else (e.g. `main`) use the dropdown menu to select and switch to the `develop` branch.
    
    Remember: any time you want to make a new change to the SC source code, you’ll want to *start from the `develop` branch*. Any changes you request to be merged into SuperCollider are submitted to the *upstream* `develop` branch for review. If accepted they get merged there, where they stay until a release manager merges all new changes from `develop` to `main` for the next SC version release. 
    
2. You can now create your own new *feature branch*, to begin your work. From the menu bar, select **Branch → New Branch…**

<p align="center">
<img width="700" alt="Screenshot 2024-04-17 at 20 22 45" src="https://github.com/mtmccrea/supercollider/assets/923342/0faec20e-ca5e-4d54-af16-225f1d11b192">
</p>

3. Give your branch a descriptive name. 
Use the naming [convention](https://github.com/supercollider/supercollider/wiki/Creating-pull-requests#creating-a-topic-branch) of `topic/brief-description-of-change` . Using the `topic/` prefix helps distinguish it from other types of branches created for other development work.
4. Click **Create Branch**.
**Note:** Creating your feature branch from `develop` means any new changes you make are built on top of all previous changes contained in the `develop` branch, but your changes are unique to your new feature branch until they are later merged into, and become part of, the `develop` branch.

You now have your first feature branch and you’re ready to start making changes!

_Let’s go._

<!----------------- SETTING UP THE HELP SYSTEM FOR TESTING ------------------>
## Setting up the Help system for testing

In this tutorial, we’re going to make changes to a documentation page. We won't alter the actual page we see in the Help system. Rather, we'll edit the source file that is used to _generate_ the (HTML) page we see int he Help system. 

To test the changes we won't need to build a new SuperCollider application. Instead, we just tell SuperCollider to look for the source files for its Help system in our new repo, instead of its usual internal help source directory.

1. Open SuperCollider…

2. Set the `helpSourceDir` to point to the *HelpSource* directory in your new repo by running the following lines:
    
    ```supercollider
    ~defaultHelpDir = SCDoc.helpSourceDir; // store the current (default) help dir
    SCDoc.helpSourceDir_("/Path/to/my/supercollider/HelpSource");
    SCDoc.indexAllDocuments(clearCache: true); // force update from source file
    ```
    
    - The first line stores the default help source directory path to `~defaultHelpDir`, in case we want to switch back to it later.
    
    - Calling `SCDoc.indexAllDocuments(clearCache: true)` updates the file path of the source files used to generate the HTML Help files. So that when we tell the Help files to reload, they’ll be rebuilt using the source files in the specified *HelpSource* directory (the ones we’ll be changing).
    
3. Open the Help Browser. 

    At the bottom of any SC documentation page, you will see a footer indicating the source file used to render that page. It should show a path to a file in your repository.
    
    - If not, it may be the case that you already had the Help Browser open when running the above code, so the page hasn’t actually been re-rendered. To do this, click the **Reload** (circular blue arrows) at the top right of the Help Browser, next to the text search field.

<p align="center">
<img width="625" alt="Screenshot 2024-04-17 at 0 39 48" src="https://github.com/mtmccrea/supercollider/assets/923342/5a4d76c1-2788-4461-bcce-2103207e74bb">
</p>

This should refresh the page, with the proper source file shown in the footer. You’ll click this Reload button every time you save new changes to the document’s source file and want to render the results.
    
  - Note: if there were any problems opening the Help system after running the above code, it may be the path to the *HelpSource* directory was not correct. You can try resetting the source directory back to the default with
    
    ```supercollider
    SCDoc.helpSourceDir_(~defaultHelpDir);
    SCDoc.indexAllDocuments(clearCache: true);
    ```
    
    and Reload. If it’s still broken/stuck you can hard-reset back to the default Help system from the Menu with **Language → Reboot Interpreter** and try again.


<!----------------- MAKING CHANGES ------------------>
## Making changes

Let’s edit a Help file!

1. Navigate to your new local *supercollider/HelpSource/Classes* subdirectory, and locate the file *Buffer.schelp*.
    
    All of the SC class Help files live in the */Classes* subdirectory, while other types of SC documentation files will be in their respective categorical subdirectories: */Guides*, */Tutorials*, */Overviews*, */Reference*, etc.
    
2. Open *Buffer.schelp*. It will open automatically in SuperCollider. 
    
    You can use any other text editor or IDE of your choice, but you’ll be viewing the rendered help file in the Help Browser, so it can be helpful to make basic edits using the SC IDE. Also, SC has basic syntax colorizing support for *.schelp* files, which make it a bit easier to read and edit.
    
3. Make some changes!
In this example, we’ll update the `Buffer:*sendCollection` method example to use the [recommended style](https://github.com/supercollider/supercollider/wiki/Style-Guidelines%3A-SuperCollider) for SuperCollider code.

<p align="center">
<img width="678" alt="Screenshot 2024-04-17 at 20 23 59" src="https://github.com/mtmccrea/supercollider/assets/923342/ebcc13ef-80bb-46ad-b760-177769b8725e">
</p>

A couple things stand out: 

- the `action` function arguments to both `*sendCollection` and `-get` methods are mixing styles—one uses the `arg` keyword to specify the function argument `buf`, while the argument `msg` is specified using pipes. We want to use the 
[correct style](https://github.com/supercollider/supercollider/wiki/Style-Guidelines%3A-SuperCollider#rule-use-pipes-instead-of-the-arg-keyword-to-express-parameter-lists) of pipes.
- We’ll also want to add 
[spaces inside any curly brackets](https://github.com/supercollider/supercollider/wiki/Style-Guidelines%3A-SuperCollider#rule-add-spaces-within-curly-brackets--but-not-parentheses--square-brackets--or-argument-lists-), 
space after commas, and [no need for semicolons](https://github.com/supercollider/supercollider/wiki/Style-Guidelines%3A-SuperCollider#recommendation-dont-place-a-semicolon-after-the-final-statement-of-a-method-or-function) if the statement is at the end of the function.

Search down the *Buffer.schelp* file to find where the changes need to be made:

```supercollider
method:: sendCollection
Stream a large collection into a buffer on the server using multiple setn messages. Returns a Buffer object.
...

discussion::
This allows for larger collections than setn, below. This is not as safe as link::#*loadCollection:: above, but will work with servers on remote machines. The sample rate of the buffer will be the sample rate of the server on which it is created.
code::
s.boot;
(
a = Array.fill(2000000,{ rrand(0.0,1.0) }); // a LARGE collection
b = Buffer.sendCollection(s, a, 1, 0, {arg buf; "finished".postln;});
)
b.get(1999999, {|msg| (msg == a[1999999]).postln});
b.free;
::
```

After editing:

```supercollider
code::
s.boot;
(
a = Array.fill(2000000, { rrand(0.0,1.0) }); // a LARGE collection
b = Buffer.sendCollection(s, a, 1, 0, { |buf| "finished".postln });
)
b.get(1999999, { |msg| (msg == a[1999999]).postln });
b.free;
::
```

After saving the change click the **Reload** icon in the top right of the Help Browser and see the change take effect. 💫

<p align="center">
<img width="671" alt="Screenshot 2024-04-17 at 20 24 29" src="https://github.com/mtmccrea/supercollider/assets/923342/81c40aaa-2b62-423e-ad17-f1b434e9fe3c">
</p>

Soooooo much better! 🤩

    - Note: you can view the original help file that you’re replacing by resetting the `SCDoc` source directory back to the one bundled with the SuperCollider app:

    ```supercollider
    SCDoc.helpSourceDir_(~defaultHelpDir)
    SCDoc.indexAllDocuments(clearCache: true) 
    ```

4. Head back over to GitHub Desktop. 

    You’ll see the changes show up in the list of changed files on the left, and in the file difference (“diff”) display on the right.

<p align="center">
<img width="800" alt="Viewing the diff of your changes" src="https://github.com/mtmccrea/supercollider/assets/923342/d28534e4-bafb-407e-bc35-9802ef3e93ab">
</p>

5. Inspect the changes.

    - Look closely at the diff to make sure all of your changes are there, and that you didn’t change anything you didn’t intend to. If you need to make any further changes, return to SC, make those changes, and, _**importantly**_, test the changes again. 

    Once your satisfied with your work, you’re ready to save them in your repo’s history by “committing” them.


<!----------------- SAVING YOUR CHANGES LOCALLY AND REMOTELY ------------------>
# Saving your changes locally and remotely

You can see that this change is listed in the **Changes** tab (upper left), meaning the change is “staged” locally (saved on your local machine), but is not yet *in your repo’s history*. The changes need to be “committed” (saved) to the repo’s history.


<!----------------- COMMIT: SAVE YOUR CHANGES ------------------>
## Commit: save your changes

Committing creates a kind of milestone in the history of your work (and in fact the history of the whole SuperCollider project), and serves two purposes:

1. You can roll back to this milestone in the future, either temporarily or permanently. 
This is useful, for example, if you want to abandon new work that went in the wrong direction, or you want to retrace your work to find out where an unexpected bug was introduced.
2. It allows yourself and others to look back over the history of the changes to comprehend at a glance what has been changed. (Especially useful if you return to this work far into the future.)

For these reasons, you’ll want to make commits in small “work units” which are fully functional, so that if you return to any point in the history everything still works (i.e. don’t commit non-working changes). 

Give each commit a descriptive title and a description if necessary. We use a specific [commit message format](https://github.com/supercollider/supercollider/wiki/Creating-pull-requests#git-commit-message-format) to help reviewers quickly assess the changes you’ve made. Namely: `component: sub-component: short description of changes`. 

The commit message should be very concise. If you want to elaborate, provide rationale, references other Issues, Discussions, or Pull Requests, you can add that to the Description field.

Here’s what it looks like in this example: `docs: Buffer: update style in sendCollection example`:

<p align="center">
<img width="800" alt="Write a commit message" 
src="https://github.com/mtmccrea/supercollider/assets/923342/cd24d69b-7a40-4097-9732-511e4d70a8cf">
</p>

Now click the **Commit to topic/…** button.

The diff disappears and you see the status “No local changes”. This means your code has all been saved into the repo’s history!


<!----------------- PUSH: UPLOAD YOUR CHANGES ------------------>
## Push: upload your changes to your GitHub origin repo

Click on the **History** tab in the upper left and you’ll now see the change you made at the top of the long list of all other changes in SuperCollider’s history (from the `develop` branch, from which you created your feature branch). 

Notice there’s an arrow next to your commit, meaning that it doesn’t yet exist in your remote *origin* repo on GitHub.

<p align="center">
<img width="800" alt="Changes need to be pushed to your GitHub repo" 
src="https://github.com/mtmccrea/supercollider/assets/923342/b07427f9-c410-4cd4-bcfd-43330e160553">
</p>

To “push” (upload) it there, click **Publish Branch** in the top right.

This pushes your local feature branch, with the commit stored on it, to the *origin* repo on GitHub. ☁️

You can confirm this by going to you forked repo on GitHub. You’ll see a banner there indicating that you’ve updated the repo, and you’ll notice your commit message listed as the most recent commit:

<p align="center">
<img width="800" alt="Publish and push your changes" 
src="https://github.com/mtmccrea/supercollider/assets/923342/157d10e8-19f9-4bcf-805d-65f9bc48fe1f">
</p>

<!----------------- MAKING MORE CHANGES ------------------>
## Making more changes

Not done yet? 

Let’s say that while you were making your changes to the help file, you noticed a couple other changes you’d like to make, which are related to the change you just made (this is important: all Pull Requests should have commits representing changes related *only the the feature / topic being proposed*).
In this case, say you noticed the example in the `Buffer:*loadCollection` method documentation also needed some style updates. Let’s fix those too…

1. Make the changes to *Buffer.schelp.*
2. Reload the Help Browser window (button on the top right).
3. Test the example code that you changed to make sure it still works.

Head back over to GitHub Desktop. Your changes will show up again in the **Changes** tab.

Review the diff to confirm your changes are all intended and complete.

Add your commit message.

<p align="center">
<img width="800" alt="Add a message to your second commit"
src="https://github.com/mtmccrea/supercollider/assets/923342/416e333b-e11c-46d4-8f73-151155b7b325">
</p>

Click **Commit.**

In the **History** tab, you’ll now see your *two* commits listed. The most recent commit again has an arrow next to it indicating it needs to be pushed to your remote *origin* repo, which you can do by clicking **Push origin** at the top right (where it previously said **Publish Branch**).

Great! You can call your changes done and skip to [Submitting your changes in a Pull Request](https://www.notion.so/Submitting-your-changes-in-a-Pull-Request-cc8474eb1e5b4e93afc8b398474b9e48?pvs=21).

Or … you can consider a couple more tips. Before you push your changes, perhaps you’re thinking that these changes are very similar and may not need to be considered *separate* changes, they could just be one change…

### A more advanced tip: squashing commits

You can compress multiple changes into one, by *squashing* the commits (merging them into one). To do this, shift-click to select both commits in the **History** list, then right-click to select **Squash 2 Commits…**

<p align="center">
<img width="700" alt="Select multiple commits in the History, right click, squash commits."
src="https://github.com/mtmccrea/supercollider/assets/923342/7a3bcfc0-4a18-4878-86cf-c949419b180c">
</p>

You’ll then be presented with a dialog to update the new *single* commit message and description that will replace the previous two. It auto-populates with the most recent commit message by default, and any other messages from commits being squashed into the **Description** field. In our case, a single message without a **Description** will be enough:

<p align="center">
<img width="482" alt="Give the squashed commits a new Description."
src="https://github.com/mtmccrea/supercollider/assets/923342/a3d519a1-5022-4a53-8be3-859d1df95c78">
</p>

You’ll be asked whether your sure you want to squash… it’s worth considering because you can’t undo this!

### Force-pushing after changing branch history

You’ll now this this single squashed commit in the history, with the arrow next to it indicating it hasn’t yet been pushed to your remote *origin* repo. Note that the **Push origin** button now says **Force push origin.** This is because your first commit was pushed to the remote repo, but now you’ve overwritten that commit in your *local* repo by squashing it with your second commit. This created a new commit that replaces both previous commits. As the name implies, *force pushing* it will force your remote repo to be in sync with your local repo by overwriting your first commit there with this new one (which contains both of your changes).

You can also *Force push* from the menu bar: **Repository → Force push…**

- A note of caution about force pushing
    
    *CAUTION*: In general, you only want to *force* push to your remote repo *if you’re the only one making changes to your branch*. If you were collaborating with someone else to make changes on a shared branch, they would be making updates to the remote repo as well. You would both periodically pull each others changes into your local copy to build on top of. This requires that you have an *exact* shared history. Because *force* pushing overwrites that shared history, your collaborator may have pulled your previous commits to build on, but you then overwrote them so you both have divergent histories!
    

Note: Because *force push* performs a rewriting operation to your changed files under the hood, you may be prompted by your IDE that the file you were editing has been changed externally. That’s ok. In the case of the SC IDE, just click “Reload” when prompted.

### More advanced tips: amending, undoing, reordering, or returning to previous commits

Just as you can select commits in the **History** list to squash them, GitHub Desktop lets you make other changes to your commit history. For example:

- **Undo the most recent commit.** You can right-click the most recent commit to *undo* it. This reverses the operation of pushing the **Commit** button, effectively removing the change from the history list, but your changes and commit message will still be there, staged and ready to commit again after you make your update to it.
- **Amend the most recent commit.** You can right-click the most recent commit to *amend* it. This leaves the code changes in the history, but allows you to modify the Message and Description attached to it.
- **Reorder commits.** Drag commits around in your **History** list to *reorder* them. Be careful… if changes in a commit rely on previous commits, reordering them require you to manually resolve the differences between them which can get messy (you’ll learn this eventually 😉)
- **Checkout a previous commit.** You can right-click any commit to *check it out*. Doing this rewinds the state of your repo to that point in history, removing all changes, any new files, etc. that were added after that commit. This change is actually happening to the files on your computer. But don’t worry, the history that follows that commit is still intact and can be replayed you bring you back up to the most recent commit.
    - Note: After checking out a past commit, the GitHub interface may look confusing—it appears commits after the one you checked out have *disappeared*. But notice that the **Branch** dropdown menu indicates that you’re in a *Detached HEAD* state. This just means you’re floating in the history of your repo, and reminds you not to be making any changes to files while your in this state (the proper way to make changes at some point in the history is to create a new branch for that).
    
    To *return* to the state of the most up-to-date commit on your branch, just select your branch from the **Branch** dropdown menu (the one that currently says *Detached HEAD*).


<!----------------- SUBMITTING YOUR PULL REQUEST ------------------>
# Submitting your changes in a Pull Request

<!---------------- MAKE SURE YOUR BRANCH IS UP TO DATE ---------------------->
## Make sure your branch is up to date

You’ll be submitting your feature branch changes to be added to the *upstream* `develop` branch. This means they need to have a shared history in order for your changes to be added onto the “tail end” of the *upstream* repo’s history. If some time has passed while making your changes (it’s not uncommon for changes to take days, weeks, months…), you’ll want to update your *local* repo and feature branch to be sure it includes any changes that have been made *upstream* to the `develop` branch while you’ve been working on your feature branch.

GitHub Desktop makes this easy with one step:

1. Menu → **Branch → Update from upstream/develop**

<p align="center">
<img width="361" alt="Update your local feature branch with changes on the upstream develop branch."
src="https://github.com/mtmccrea/supercollider/assets/923342/a82988ec-ae8d-4782-8749-220bcaeb7a5c">    
<p align="center">

- More background
        
        This is performing an operation under the hood called *rebasing,* in which any new upstream commits are *pulled* from *upstream/develop*, and your branch changes are “replayed” again from the up-to-date `develop` branch (the new “base” to your branch is the updated last commit in the `develop` branch). GitHub Desktop can do this in one step because it knows your branch is based on the `develop` branch.
        
        Note: this doesn’t affect your *local* `develop` branch, so if you wanted to update that branch with the latest upstream changes, you would just switch to (checkout) that branch and pull from *upstream* `develop`. 
        
    
    As long as there have been no *upstream* changes to the same parts of files you’ve changed, this should resolve without issues. Otherwise, you may encounter a “merge conflict”, in which case you’ll need to resolve how these differences will be merged together in a code editor. (We won’t cover that here.)
    
Now you’re ready to submit your Pull Request.


<!---------------- CREATE THE PULL REQUEST ---------------------->
## Create the Pull Request

You’ll be submitting your feature branch changes to be added to the public *upstream* `develop` branch. GitHub Desktop knows this so it will automatically take you to GitHub to do this when you select **Branch → Create Pull Request**

<p align="center">
<img width="401" alt="Create a pull request from GitHub Desktop"
src="https://github.com/mtmccrea/supercollider/assets/923342/e1a449f1-0898-4971-a585-fab2778a5c45">
</p>

You can also create a Pull Request from the GitHub page of your `supercollider` fork by viewing your feature branch, and a banner will show at the top of the page giving you the option to create a Pull Request.

<p align="center">
<img width="700" alt="Create a pull request from your GitHub branch page."
src="https://github.com/mtmccrea/supercollider/assets/923342/9b789630-0164-4ca4-b367-01a583fddf40">
</p>

<!---------------- THE PULL REQUEST TEMPLATE ---------------------->
### The Pull Request template

On GitHub, the Pull Request is initiated with the PR template:

<p align="center">
<img width="800" alt="The PR template."
src="https://github.com/mtmccrea/supercollider/assets/923342/fa933a9c-8f77-413a-80ef-fb6fac377659">
</p>

First, confirm some details:

- [ ]  The proper branches are being merged: 
your feature branch `topic/docs-buffer-example-style-update` from your `yourname/supercollider` _origin_ repo , 
_into_ the  *upstream* `supercollider/supercollider` repo, `base:develop` branch.
- [ ]  The status reads: ✓ **Able to merge.** If not, you may need to go back and [rebase your feature branch](#Make-sure-your-branch-is-up-to-date).
- [ ]  **Add a title**. The default title is your most recent commit message, but update it to be a complete, concise phrase of what your change is.
- [ ]  Fill out *all of* the **Description template**. It’s important not to skip any fields.
    - Provide as much detail as possible as to why your changes are needed and why you chose this particular solution/implementation. 
    - If the work is ready to be reviewed by others, all check boxes should be filled with an ‘x’ in the **To-do** list. 
      - If you check the **Ready for review** box, it’s important that the work is ready to be discussed towards a merge.
      - Don’t check this box if you still plan on pushing new work to this branch (this updates the PR automatically). For example, you may be pushing your work here for discussion with a working group, for curious onlookers, or if you have specific implementation questions you’d like to discuss with others.

Submit your PR, you're done for now!


<!----------------- THE REVIEW PROCESS ------------------>
# The Review process

Reviewers look at Pull Requests on a regular basis, and sometimes in a public meeting in the case of larger PRs. The meeting times are announced on the [scsynth forum](https://scsynth.org/t/dev-meetings-schedule/250?u=mike) and on Slack.

You can expect feedback and requests for changes, even for seemingly minor changes. There are community members with years of experience across the SC code base and user experience, they may offer perspective you hadn’t considered while making changes in the context of your situation. 

Even documentation changes may receive requests for grammar, punctuation, rewording, or content and structural revisions. This due diligence really helps the overall quality and consistency of the project. Please remain open and responsive, the goal of everyone involved is to have your ideas and feedback integrated into SC.

Changes should to be made in a timely manner. Momentum is important for seeing the process through, and it’s important to respect everyone’s time, effort and attention. Pull requests may be closed if they aren't showing any activity.

Be aware that reviews can be backlogged for long periods of time, Reviewer activity can ebb and flow throughout the year. This is just a reality of the constrained resources of this volunteer-based project, and doesn’t reflect the perceived importance of your contribution.


<!----------------- OTHER RESOURCES ------------------>
# Going further

Once you're comfortable with the process of branching, making changes and submitting PRs, you may want to eventually start making changes to SuperCollider class files or backend C++ code. For that, you'll need to learn a few more important processes, such as the [style guidelines for SuperCollider](https://github.com/supercollider/supercollider/wiki/Style-Guidelines%3A-SuperCollider), how to build the SuperCollider app (for [Mac](https://github.com/supercollider/supercollider/blob/develop/README_MACOS.md), [Windows](https://github.com/supercollider/supercollider/blob/develop/README_WINDOWS.md) and [Linux](https://github.com/supercollider/supercollider/blob/develop/README_LINUX.md)), how to [lint and format C++ code](https://github.com/supercollider/supercollider/wiki/Cpp-formatting-instructions), and other aspects of [contributing to SuperCollider](https://github.com/supercollider/supercollider/wiki/Contributing-directory). But the underlying process of planning features, making changes, committing them in an orderly way, and submitting PRs is exactly the same.

More resources and links on that TBD...


<!----------------- OTHER RESOURCES ------------------>
# Other types of changes, workflows, and resources

How your changes [move through develop to an eventual release](https://github.com/supercollider/supercollider/wiki/Creating-pull-requests#how-a-pr-moves-from-develop-to-release-3xx).

You may find it useful to know what [Reviewer Instructions](https://github.com/supercollider/supercollider/wiki/Reviewer-instructions) are advised for reviewers.

It’s appreciated if you consider making reviews yourself to give back to contribute to the forward movement of the project! It’s ok to start small by first just contributing to discussions about open PRs and Issues, and eventually start reviewing “easier” changes, like documentation fixes.

More info here *TBD…*