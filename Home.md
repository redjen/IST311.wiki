# Workflow

## Initial setup


## Writing code and making changes

Always work on a branch that is not "master". This is not only a requirement for working with our remote repository, but provides you with several advantages. You can work on multiple versions of the project at once if you like, keeping unrelated parts of your work separate from each other and with their own history for reverting. You can "throw out" or revert work more easily. It's also easier to keep your local files in sync with the remote repository.

You should sync (pull and rebase) from the remote repository frequently. This helps you catch integration problems early and reduces the amount of work needed right before submitting.


## Steps for the git CLI

### Clone the repository

Make sure that you've accepted the invitation to be a collaborator on the project by using the [invite page](https://github.com/redjen/FoodMood/invitations). 

Download [Git Bash](https://help.github.com/articles/set-up-git/) or [GitHub Desktop](https://desktop.github.com/) then follow these instructions: https://help.github.com/articles/cloning-a-repository/

### Setup and making your changes

1. Create a local branch for your work using the master branch as the source.  
    `git checkout master`  
    `git pull`  
    `git checkout -b YOURBRANCHNAME`
1. Make your changes. Commit frequently!
1. Get the latest version of our project least once daily and always before you submit a pull request.  
    `git checkout master`  
    `git pull`  
    `git checkout YOURBRANCHNAME`  
    `git rebase master`  
1. Make sure you have tests (models and other non-VC classes) and that they all pass.
1. Check git status and make sure that all of your new files are added and all of your changes are staged for commit. You can add new files one at a time or use `git add src` and/or `git add test` if you want to add all of them. 
    `git status`
    `git add <path_to_file>`
1. Commit all of your changes. Use a brief but descriptive one-line sentence to summarize the change, create a blank line, and then add additional comments if needed to understand the change.
    `git commit -a`

### Creating the pull request and merging changes

1. Push your branch to remote.  
    `git push -u origin YOURBRANCHNAME`  
1. Go to https://github.com/redjen/FoodMood/pulls and click New Request. (You can also click the "new pull request" button on https://github.com/redjen/FoodMoodif yours was the most recent push).
1. Set the base to master and compare to your branch.
1. Add a succinct description of your changes. The summary should be one sentence.
1. Add the other group members to the "Reviewer" field on the right to send a notification.
1. … but also send a message on Hangouts and ask someone to review your code.
1. Once the change is approved, go to your pull request and click the "squash and merge" button.

### Clean up your local repository
1. Pull your change and other recent changes.
    `git checkout master`
    `git pull`
1. Delete the branch you created if desired.
    `git branch -d YOURBRANCHNAME`