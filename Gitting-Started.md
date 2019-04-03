First of all, I'm sorry about the "git" pun in "gitting started". I've tried so many times to cut back on the git puns, but I just can't seem to do it. I've decided to just stop fighting the urge. Maybe there's a 12 step program or something that I should join...

# Setting up Github repo
I believe that the easiest way to coordinate your changes with mine will be to create a fork of this repository on github:
 * Create a [github account](https://github.com) (if you don't already have one)
 * Navigate to the [UnfinishedTicketToRide repository](https://github.com/nathanwonnacott/UnfinishedTicketToRide)
 * Click on the "Fork" button

You now have your own repository which is basically a copy of my own. Note that when I make changes to my repository, you will not see them in your fork. You'll have to pull those changes in [manually](#Pulling-in-updates).

# Using Git and Eclipse

You can use an IDE other than Eclipse, but I will only be writing instructions for eclipse. If you choose something else, then you're on your own. Some may also prefer to do all of the git steps from the command line (not a bad way to go). Just remember that if you do any git commands from the command line, but do your development in Eclipse, make sure to refresh your workspace in eclipse each time that git modifies any files.

## Cloning your repository
1. Google how to clone a repository in eclipse
2. Follow the steps
Note that you might have set up some ssh keys and such, but github has some pretty good instructions.
## Making your own branch
The main branch in the unfinished repository is called "unimplemented". You will want to keep all of your changes in a separate branch. Before you make any changes, create your own branch to work in. Again, googling around should help you out here.
You should then push your branch to your forked repository on github.
## Making commits
Git breaks up the change history of source code into commits. I would encourage you to create frequent small commits with descriptive commit messages. This creates a convenient save point you can revert back to if you want and allows you to view the history so that you can remember why you made each change. Each time you make a commit, make sure that you are making the commit on your branch, not on "unimplemented". I also recommend that as you make your commits, that you push them  to your forked repository so that it is saved there as well.
## Pulling in updates
I will periodically be making changes to the unimplemented branch in my repository. You will need to be able to merge these changes into your branch in order to complete the assignment. There are a few ways you could approach this, but this is my recommendation:
 * Make sure that all of your current changes are committed
 * The first time you are doing this, add my github repository (not your forked one) as second remote. Call it something to make it clear that it is my unfinished repo as opposed to yours.
 * Checkout the `unimplemented` branch.
 * Pull from the unimplemented remote
 * Take a moment to review the changes (there are a few ways to do this on gitlab, git, and eclipse)
 * Push the changes to your forked remote (optional)
 * Checkout your working branch
 * Merge the `unimplemented` branch into your working branch
 * If there are merge conflicts, then resolve them, and then commit them
 * Push your branch to your forked remote

Be careful when you have two remotes to make sure that you're always pushing/pulling to/from the appropriate remote

# Issues
Git is a little tricky to be completely honest. It is very powerful and I love using it, but I would be lying if I said that it never caused me any headaches. The good news is that there are a lot of people out there using it, so you can usually find a lot of help online. Also, feel free to reach out to me via email if/when you run into issues.