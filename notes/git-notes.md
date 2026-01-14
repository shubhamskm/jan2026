# Git Notes

## How to Create a GIT REPO
Step 1: Create a Folder
$ mkdir folderName
Step 2: Cd Into That Folder
Step 3: Make That folder a GIT Repo
$ git init

# HOw to check The Current Branch
$ git status
or
$ git log


## How to create, stage and Commit a file
### Create a file
$ vim/code/nano fileName.extension
### Stage/Track the file
$ git add fileName/folderName/.
### Commit the File to GIT
$ git commit -m "The Commit Message"

## How to UnStage a file
$ git reset fileName
or
$ git rm --cached fileName#

## How to See all the Commits
$ git log
or
$ git log --all
or
$ git log --graph

## How to add a commit without any Change
$ git commot -m "msg" --allow-empty

## How to delete a Commit
$ git reset HEAD~<NUMBER>

## Commit a Modified File
1. Modify the file
2. Stage the File
3. Commit the file

## How to revert back to Previous/Specific version?
### previous Version
$ git checkout -- fileName
### Specific Version
$ git checkout GITHASH fileName

## How to create a Branch
$ git branch branchName
## How to see all the branches
$ git log --all

## How to switch to another brach
$ git checkout branchName

## How to Merge a Branch
1. Goto the brach where you want other branch to merge to
$ git checkout branchName
2. merge them (and we don't write the current active branch name)
$ git merge branchNameThatWeWannaMergeInActiveBranch

## How to Delete a Branch
$ git branch -d branchName


# GITHUB #

## How to create git REPO?

### Option 1: Goto Github.com -> Repo -> New button -> Fill the form -> Copy the URL

### Option 2: $ gh repo create -> Follow instructions -> COPY the URL


## Link the REMOTE (GITHUB) with local REPO
$ git remote add name/origin URL

## How to See Remotes
$ git remote
will only show you the remote name
or 
$ git remote -v
to view more info about the remote like URL 


## How to PUSH Files to Remote (GITHUB)
$ git push where/remoteName/origin whichBranch/master/main



## How to Clone a REPO?
### Don't create a Local Repo or a Folder
### goto a location -> $ git clone URL 
This will create a folder at the current location and everthing will be inside that folder









