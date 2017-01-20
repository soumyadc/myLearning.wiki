# GIT COMMANDS

#### Normal Info commands

    git@myserver:soumyadc/myproject.git - This is our original project link

#### To clone branch on local machine (Currently userconntrack is main branch)

    git clone http://myserver:soumyadc/myproject.git --branch branch_name   
    
    OR
    
    git clone http://myserver:soumyadc/myproject.git
    git checkout -b <branch-name> <origin/branch_name>  - create a new branch from origin/branch

#### Other importent commands
    git checkout -b <branchname> - Create a new branch and switch to it
    git status
    git log     - To check logs
    git remote –v   - Gives you remote repository path
    git branch  - check the current branch
    git checkout <branchname>   - Switch from one branch to another
    git add <filename>   - add the file in the staging area
    git reset <filename> - remove a file from the staging area
    git checkout -- <filename>  - revert all the changes done in the file. go back to last commited state
    git rm <filename> - remove a file from local repo and stanged it. it needs to be followed by git commit

### Branch
    git branch - displays the current branches in local repo
    git branch -a    - list all branches 
    git checkout <branch name>  - switch to a branch
    git branch -d <target branch> - delete the <target branch>
    git remote add -t $BRANCH -f origin $REMOTE_REPO  - add a remote branch from a remote repo
    git checkout -b <branch-name> <origin/branch_name>  - create a new branch from origin/branch
    git branch <branch-name> <origin/branch-name>
    git clone $REPO_URL --branch $BRANCH    - clone a branch from repo

### Merging
    git merge <src branch>  - merge the changes from <src branch> to local/current branch
    git cherry-pick <commit-hash> - pick a single commit and merge it to current branch
 
    git rebase master <branch>  - rebase the branch from latest master
                     A---B---C topic
                    /
               D---E---F---G master
    after rebase the branch topic become -
                             A'--B'--C' topic
                            /
               D---E---F---G master


#### DIFF Commands
    git diff –cached
    git diff HEAD
    git diff --staged  - show the diff in the staged files
    git diff <source branch> <target branch> - To get diff between two branches
    git diff <commit Id1> <commit Id2>  - diff based on commit id’s
    git diff origin/branchname  - Gives you diff between local working repository and main branch
    git diff origin/branchname~3    - Gives you diff between local repository and 3rd most recent commit

    git diff-tree -r --name-only <commit id>  - print the list of affected files in a commit id
    git show <commit id>     - Give the detail of a particular commit by commit id

#### Using VIM DIFF for git diff output

    git difftool <option>


#### PATCH CREATION Commands (on main branch)

    git format-patch origin/branchname
    (creates a patch file w.r.t main branch and current working directory)
    -o /Path-to-patch   - O option use to save patch on specified path
    -s                  - s option is used to create signed off committer in the patch file.

Pushing code to original branch

    git add <filename>                  - file to which we are adding
    git commit -m "commit message"      - To give comments
    git commit -a -m "commit message"   - **if directory we are pushing
    git push -u origin <branchname>     - Push the code to original Branch
 

#### MISCELLANEOUS Commands

    git fetch       - Gives you information if any changes happened in main branch by some other user
    git pull        - Get those changes and sync up your local directory with main branch

# Some use cases

## Moving changes from one repo to another repo
Support you have one repository repo1. You have created another repository repo2. And you want to move changes from repo1/master to repo2/master.

    cd repo2
    git checkout -b merging-branch master
    git remote add repo1 **url-of-repo1**
    git fetch repo1
    git merge repo1/master
    <resolve the conflicts and commit>
    git push origin merging-branch 
    git remote rm repo1


