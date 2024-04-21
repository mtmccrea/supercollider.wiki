Have an idea of something you’d like to contribute to SC, but don’t know how to use git? Have you been looking at the same typo in a Help file for years and want to fix it once and for all?

This tutorial will walk you through the steps of cloning the SC source code, making a change to it, and submitting that change as a Pull Request for review for inclusion in your favorite music making application, SuperCollider.

We’ll use GitHub Desktop so you won’t need to use git directly, or the command line, at all. But you’ll learn the basic git workflow which might be helpful for learning git later.

# Preliminary steps

1. The SuperCollider source code lives on GitHub, so in order to author a change [you’ll need a GitHub account](https://docs.github.com/en/get-started/start-your-journey/creating-an-account-on-github).
2. You’ll need the [GitHub Desktop](https://desktop.github.com/) application. This is your graphical interface to source code control with git.
    1. Open GitHub Desktop and sign into your GitHub account within the app—you’ll either be prompted to log into GitHub when first opening the app, or you can log in from the menu **GitHub Desktop → Settings**.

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


# Get your own copy of SC

1. Once you have your GitHub account set up, head over to the [Supercollider repository](https://github.com/supercollider/supercollider).
    1. You’ll create a *fork*, or copy, of the repository to store in your own GitHub account. The public SC repo is the *upstream* repo. Your fork will be your *origin* repo.
    Click the **Fork** button at the top right…

<img width="800" alt="Screenshot 2024-04-16 at 21 29 10" src="https://github.com/mtmccrea/supercollider/assets/923342/3f1f4677-cb9d-4b4e-bc62-bcb6bb9eb540">

When prompted to create a fork, choose an owner (in case you have multiple options), and feel free to just leave all the rest of the defaults, click **Create Fork**, and move to the next step.

- More details and options
    - You could give your fork of SC a unique name, which can be helpful to easily spot *your* version at-a-glance in the future. For example, if Aphex Twin were forking SC, they may call their copy *supercollider-at.*
    - Another option, indicated by the bottom check box, is to copy only the `develop` branch. Deselecting this will copy *all* branches from the upstream repository (there are many).
        
        How do I know if I need more than the `develop` branch? 
        
        Any future changes you make will be on a new branch that you create in your fork (copy) of SC. That new branch will (nearly) always stem from, and be submitted back to, the `develop` branch. So it’s ok to just copy  the `develop` branch for now. You can always get the other branches later. 
        But if you expect to get more involved with SC than making just a couple of changes from time to time, it will make sense to deselect this checkbox and get all the branches. E.g. for longer-term projects it can be useful to compare your changes to other branches, namely `main`, which reflects the current SuperCollider release in circulation.

<img width="800" alt="Screenshot 2024-04-16 at 21 36 55" src="https://github.com/mtmccrea/supercollider/assets/923342/088d1eac-7e00-47cb-b821-22522700125a">

After creating your fork of supercollider, you’ll be taken to your origin repository on your GitHub account. Note the url: https://github.com/yourGitHubUsername/supercollider.
Congratulations, you have your very own SuperCollider 😊

<img width="800" alt="Screenshot 2024-04-16 at 22 02 49" src="https://github.com/mtmccrea/supercollider/assets/923342/b65321e4-b041-43b2-b475-721d0bd14788">

## Get your *local* copy of SC to edit

Your fork of SC is stored in your GitHub account. To make changes to the code you’ll need a *local* copy on your computer. There are two ways to do this:

1. Clone (download) directly from [GitHub.com](http://github.com/).
    1. On the GitHub page of your SC fork, click the **Code** button and you’ll see an option to *Open with GitHub Desktop*.
        
        
<img width="800" alt="Screenshot 2024-04-16 at 22 08 29" src="https://github.com/mtmccrea/supercollider/assets/923342/8d4504db-d126-4cd0-9552-135586705a51">

        
        This will take you to GitHub Desktop and prompt you to clone the repository. 
        
2. Clode (download) it from within the GitHub Desktop app. 
In the app, click **File → Clone Repository…** You’ll be prompted with the dialogue to choose a repository to clone…

Finally, choose a **Local Path** **where you’d like to store the *local* copy of the repository. 

- Considerations
    
    You might already have, or want to create, a directory in your home or documents folder where you keep source code, like */src* or */dev*, etc. Enter the path or click **Choose…** to search for it**.**
    
    - **Note:** if you’ll be building the supercollider application (we won’t in this tutorial and it’s not needed for just making changes to Help files), lots of build files will be generated which may refer to this location, so if you move this folder later, you may have to re-initialize the build process. Better to choose a place you want to keep it for a while 🏖️

Click **Clone.**

**Note:** you may be prompted whether you want your local repository to be configured to contribute to the *upstream* project. Agreeing to this will make your future pull requests a bit more streamlined.

With SuperCollider freshly cloned, you’ll see something like this:

<img width="640" alt="Screenshot 2024-04-16 at 22 26 54" src="https://github.com/mtmccrea/supercollider/assets/923342/ec2e7545-1432-446c-a2c7-ff43c3209662">

Everything went ok?

SuperCollider’s DNA is now _in your computer_.


# Get ready to make changes

Getting close!

Let’s review. You have interacted with three copies of the same repository:

- The *upstream* (remote) repository: the public version of SC on GitHub, which is where you eventually want your changes to be merged.
- The *origin* (remote) repository: the forked **copy of the *upstream* repo that you have in **your GitHub account.
- The *local* repository: the local copy of your *origin* repo, cloned onto your computer. This is where the work happens.

## Create your feature branch

1. Note the **Current Branch** dropdown menu—it should say `develop.` If it says anything else (e.g. `main`) use the dropdown menu to select and switch to the `develop` branch.
    
    Remember: any time you want to make a new change to the SC source code, you’ll want to *start from the `develop` branch*. Any changes you request to be merged into SuperCollider are submitted to the *upstream* `develop` branch for review. If accepted they get merged there, where they stay until a release manager merges all new changes from `develop` to `main` for the next SC version release. 
    
2. You can now create your own new *feature branch*, to begin your work. From the menu, select **Branch → New Branch…**

<img width="700" alt="Screenshot 2024-04-17 at 20 22 45" src="https://github.com/mtmccrea/supercollider/assets/923342/0faec20e-ca5e-4d54-af16-225f1d11b192">

3. Give your branch a descriptive name. 
Use the naming [[convention](https://github.com/supercollider/supercollider/wiki/Creating-pull-requests#creating-a-topic-branch)](https://github.com/supercollider/supercollider/wiki/Creating-pull-requests#creating-a-topic-branch) of `topic/brief-description-of-change` . Using the `topic/` prefix helps distinguish it from other types of branches created for other development work.
4. Click **Create Branch**.
**Note:** Creating your feature branch from `develop` means any new changes you make are built on top of all previous changes contained in the `develop` branch, but your changes are unique to your new feature branch until they are later merged into, and become part of, the `develop` branch.

You now have your first feature branch and you’re ready to start making changes!


# Let’s go

## Setting up the Help system for testing

In this tutorial, we’re only making documentation changes which don’t require the SuperCollider application to be built from scratch for testing the changes. But we will need to tell our local SuperCollider app to look at our new repo for its Help system source files so that we can test the changes we’ll be making, instead of its usual internal help source directory.

Open SuperCollider…

1. Let’s set the `helpSourceDir` to point to our repo’s *HelpSource* directory:
Enter the path to the /*HelpSource* directory in your local repo and run the following lines:
    
    ```jsx
    ~defaultHelpDir = SCDoc.helpSourceDir; // store the current (default) help dir
    SCDoc.helpSourceDir_("/Path/to/my/supercollider/HelpSource");
    SCDoc.indexAllDocuments(clearCache: true); // force update from source file
    ```
    
    Note the first line stores the default help source directory path to `~defaultHelpDir`, in case we want to switch back to it later.
    
    Calling `SCDoc.indexAllDocuments(clearCache: true)` updates the file path of the source files used to generate the HTML Help files. So that when we tell the Help files to reload, they’ll be rebuilt using the source files in the specified *HelpSource* directory (the ones we’ll be changing).
    
2. Open the Help Browser. At the bottom of any SC documentation page, you will see a footer indicating the source file used to render that page. It should show a path to a file in your repository.
    
    If not, it may be the case that if you already had the Help Browser open when running the above code, the page hasn’t actually been re-rendered. To do this, click the **Reload** (circular blue arrows) at the top right of the Help Browser, next to the text search field.
    
    
<img width="625" alt="Screenshot 2024-04-17 at 0 39 48" src="https://github.com/mtmccrea/supercollider/assets/923342/5a4d76c1-2788-4461-bcce-2103207e74bb">
    
    This should refresh the page to reflect the correct new source file in the footer.
    You’ll click this Reload button every time you save new changes to the document’s source file and want to render the results.
    
    Note: if there were any problems opening the Help system after running the above code, it may be the path to the *HelpSource* directory was not correct. You can try resetting the source directory back to the default with
    
    ```jsx
    SCDoc.helpSourceDir_(~defaultHelpDir);
    SCDoc.indexAllDocuments(clearCache: true);
    ```
    
    and Reload. If it’s still broken/stuck you can hard-reset back to the default Help system from the Menu with **Language → Reboot Interpreter** and try again.


## Making changes

Let’s edit a help file!

1. Navigate to your new local *supercollider/HelpSource/Classes* subdirectory, and locate the file *Buffer.schelp*.
    
    All of the SC class Help files live in the */Classes* subdirectory, while other types of SC documentation files will be in their respective categorical subdirectories: */Guides*, */Tutorials*, */Overviews*, */Reference*, etc.
    
2. Open *Buffer.schelp*. It will open automatically in SuperCollider. 
    
    You can use any other text editor or IDE of your choice, but you’ll be viewing the rendered help file in the Help Browser, so it can be helpful to make basic edits using the SC IDE. Also, SC has basic syntax colorizing support for *.schelp* files, which make it a bit easier to read and edit.
    
3. Make some changes!
In this example, we’ll update the `Buffer:*sendCollection` method example to use the [recommended style](https://github.com/supercollider/supercollider/wiki/Style-Guidelines%3A-SuperCollider) for SuperCollider code.

<img width="678" alt="Screenshot 2024-04-17 at 20 23 59" src="https://github.com/mtmccrea/supercollider/assets/923342/ebcc13ef-80bb-46ad-b760-177769b8725e">

A couple things stand out: 

- the `action` arguments to both `sendCollection` and `get` methods are mixing styles—one uses the `arg` keyword to specify the function argument `buf`, while the argument `msg` is specified uses pipes. We want to use the 
[correct style](https://github.com/supercollider/supercollider/wiki/Style-Guidelines%3A-SuperCollider#rule-use-pipes-instead-of-the-arg-keyword-to-express-parameter-lists) of pipes.
- We’ll also want to add 
[spaces inside any curly brackets](https://github.com/supercollider/supercollider/wiki/Style-Guidelines%3A-SuperCollider#rule-add-spaces-within-curly-brackets--but-not-parentheses--square-brackets--or-argument-lists-), 
space after commas, and [no need for semicolons](https://github.com/supercollider/supercollider/wiki/Style-Guidelines%3A-SuperCollider#recommendation-dont-place-a-semicolon-after-the-final-statement-of-a-method-or-function) if the statement is at the end of the function.

Search down the file to find where the style needs updating:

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

After saving the change click the **Reload** icon in the top right of the Help browser and see the change take effect. 💫

<img width="671" alt="Screenshot 2024-04-17 at 20 24 29" src="https://github.com/mtmccrea/supercollider/assets/923342/81c40aaa-2b62-423e-ad17-f1b434e9fe3c">

Soooooo much better! 🤩

Note: you can view the original help file that you’re replacing by resetting the `SCDoc` source directory back to the one bundled with the SuperCollider app:

```jsx
SCDoc.helpSourceDir_(~defaultHelpDir)
SCDoc.indexAllDocuments(clearCache: true) 
```

4. Head back over to GitHub Desktop. You’ll see the changes show up in the list of changed files on the left, and in the file difference (“diff”) display on the right.
    
<img width="1156" alt="Screenshot 2024-04-17 at 20 28 50" src="https://github.com/mtmccrea/supercollider/assets/923342/d28534e4-bafb-407e-bc35-9802ef3e93ab">

    This is a good time to look closely at the diff to make sure all of your changes are there, and that you didn’t change anything you didn’t intend to.
    
    If you need to make any further changes, return to SC, make those changes, and *importantly*: test the changes again. Once your satisfied with your work, you’re ready to save them in your repo’s history by “committing” them.