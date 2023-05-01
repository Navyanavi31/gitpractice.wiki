## what is git?

Git is a widely used modern version control system for tracking changes in computer files. The term version control system suggests a system that records all the changes made to a file or set of data, so a specific version can be considered whenever needed. This feature makes the process of collaboration so feasible with all team members, making it considerably more comfortable to work over a big projec

## Git Commands

**1. git config :** The git config command is used initially to configure the user.name and user.email. This specifies what email id and username will be used from a local repository.

       git config --global user.name “any user name”
       git config --global user.email <email id> 

**2. git init :** The command git init is used to create an empty Git repository. After the git init command is used, a .git folder is created in the directory with some subdirectories. Once the repository is initialized, the process of creating other files begins.

       git init

**3. git status :** The git status command tells the current state of the repository.The command provides the current working branch. If the files are in the staging area, but not committed, it will be shown by the git status. Also, if there are no changes, it will show the message no changes to commit, working directory clean.

       git status

**4. git add :** Add command is used after checking the status of the files, to add those files to the staging area. Before running the commit command, "git add" is used to add any new or modified files.
  
      git add .

**5. git commit :**  The commit command makes sure that the changes are saved to the local repository. The command "git commit –m <message>" allows you to describe everyone and help them understand what has happened.
      
      git commit -m "commit message"

**6. git branch :** The git branch command is used to determine what branch the local repository is on. The command enables adding and deleting a branch.

      # Create a new branch
       git branch <branch_name> 

     # List all remote or local branches
       git branch -a
    
     # Delete a branch
      git branch -d <branch_name>

**7. git push :** It is used to upload local repository content to a remote repository.

      git push [variable name] master  

**8. git pull :** Pull command is used to receive data from GitHub. It fetches and merges changes on the remote server to your working directory.

      git pull URL  

**9. git merge :** This command is used to merge the specified branches history into the current branch.

      git merge BranchName  
**10. git log :** This command is used to check the commit history.

      git log  
**11. git remote :** Git Remote command is used to connect your local repository to the remote server.

      git remote add origin url
**12. checkout :** The git branch command can be used to create a new branch. Once created you can then use git checkout new_branch to switch to that branch.

       git checkout branch_name

       #create and switch branch
       git checkout -b branch_name

**13. git commit --amend :** It is used to modify the most recent commit.

      git commit --amend -m "type commit msg here"

**14. git rebase :**

**15. depth :** 