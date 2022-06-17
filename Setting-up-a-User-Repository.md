# Setting up a User Repository

# Developing in a separate repository alongside otsdaq

## To develop in a repository for a specific project, but maintain the ability to get updates to otsdaq:

Make a repository for your project:

    git init my-project-name
    cd my-project-name

  
Add the desired otsdaq repository as an upstream for your repository,
then fetch its branches:

    git remote add upstream <link to desired otsdaq repository> #(e.g ssh://p-otsdaq@cdcvs.fnal.gov/cvs/projects/otsdaq)
    git remote -v #to see your newly added remote
    git fetch upstream

  
Now add a branch

    git checkout -b my-project-name-develop

  
…and merge with the desired otsdaq branch

    git merge remotes/upstream/<desired-otsdaq-branch-name> #e.g. git merge remotes/upstream/develop
    #all files of the otsdaq repository's develop branch 
    #are now avaiable in the local branch my-project-name-develop

  
Now, as commits are made and features added, a merge with the desired
upstream branch will bring your  
project’s repository up to date with the current otsdaq repository.

    #...after some time...
    git checkout my-project-name-<branch-name> #e.g. git checkout my-project-name-develop
    git merge remotes/upstream/develop
    #fix any merge conflicts as necessary.
