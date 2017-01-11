# GIT COMMANDS

#### Normal Info commands

    git@myserver:soumyadc/myproject.git - This is our original project link

#### To clone branch on local machine (Currently userconntrack is main branch)

    git clone http://myserver:soumyadc/myproject.git --branch branch_name

#### Other importent commands
    git checkout -b <branchname> - Create a new branch and switch to it
    git status
    git log     - To check logs
    git remote –v   - Gives you remote repository path
    git branch  - check the current branch
    git checkout <branchname>   - Switch from one branch to another

#### DIFF Commands
    git diff –cached
    git diff HEAD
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
