Git Document: https://git-scm.com

This is a summary of all my personal commands I find useful with git
I've categorized and marked the git commands as the following.

*are commands that are fundamental
**are commands that are useful
***are commands that are useful only if you have a decent understanding of git.

================================

0. Prerequisites

================================

Before I explain my common commands, it's required a decent understanding on how the commits works.
I personally view them as layers/steps which indicate what you did to a particular files. 
The more consecutive the layers commits are the less conflicts you'll encounter. The conflicts only occur if a single file doesn't understand how to apply the layer. However, we can reshuffle, remove commits easily as long as the modified commits don't modify the same file.
Additionally, each commits are related to the history of its' stack.
Therefore, if you do reshuffle commits, the commit uuid will be modified, but the diffs will remain the same.

Be aware that there are couple of stages involving while using the raw git commands. (These are my terminology, please look at the git documents, for clarification). https://git-scm.com/doc

1. Un-staged
Un-staged files are files which git doesn't recognize b/c they were newly created. Some IDEs don't create un-staged files and add them to staged automatically whenever a new file is created. (Also moving/renaming a file makes the new file un-staged.

2. Staged
Files that are recognized in git and has been modified.
These are the files that appear when you apply `git diff`

3. Added
Files that are meant to be added and prepared to be part of a commit.
These files don't appear on git diff, but appears on git status
NB: These include deleted files as well.


================================
1. Cmd useful before coding

================================

*git log
	A method to view all your past commits in chronological order

**git <aliased>
    I have my local machine ~/.gitconfig asign an alias for `lg` as the following
    This enables me to list a better version of the git commit history
    
```
    [alias]
	lg = log --color --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit
  open = "!f() { git remote -v | grep $1 | grep fetch | { read x; echo ${x/*github.com://}; } | { read x; echo ${x/.git*//}; } | { read x; open https://www.github.com$x;} }; f"
```


*git branch
	Command to check which branch you're currently on as well as other branches you have locally.

	- Additional commands
		git branch -D <<BranchName>> 
			Remove local branch
		git branch -m '<<newBranchName>>' 
			Modify current working branch name


*git checkout <<branchName>>
	Command to switch branches

	- NB
		When your're working on a branch and at a staged point git would either take over the diff to the other branch or not able to switch branches at all. It's good practice to commit or stash your diffs before moving branches unless you intentionally want to convey that diff to your destination branch.
	-  Additional commands
		*git checkout -b '<<newBranchName>>' 
			Create a copy of your current branch and move your working branch to <<newBranchName>>

		**git checkout <<commitHash>> 
		    git checkouts are not limited to branches but can be applied to commitHashes and tags as well.
		    However, in order to push these changes on github you will have to create a branch with `git checkout -b <newBranchName>`
		    
	    **git checkout <<filePath>>
	        Use this in case you want to revert a diff to HEAD for a particular file.
	        I use this mostly when I want to revert a diff change while keeping the other diff.
	   **git checkout <<branch/commit>> <<filePath>>
	        Use this when you want to copy the contents of a particular file specified at a particular commit.
	        This copies the content of <<filePath>> at <<commit>> and adds to the added stage.
	        I like to use this whenever reverting local changes before creating pull requests.
	        i.e. git checkout master ./env.yml
	        
	   ***git checkout -p <<branch/commit>> <<filePath>>(optional)
	        git checkout patch is a neat feature where you can partially copy over the diffs and decide to apply or unapply.
	        This is useful when you are cleaning up a branch and only partially select related diffs. This is a feature which requires a bit of practice to get used to, but is neat in a sense where you don't necessary have to take the entire contents of a commit but have a cycle to partially implement.

**git show <<commit>>
	Shows the diff status of a particular commit default commit is HEAD (Most recent commit on the current working branch)
	- Additioanl commands
		git show <<commitHash>>
			<<commitHash>> view what changed in a particular commit.

*git pull --rebase root master
	Will explain further below.

================================

**2. Commands during development**

================================

**HEAD
HEAD is the most recent commit and is by default when you don't specify a branch
`git checkout <<fileName>>` -> `git checkout HEAD <<fileName>>`

`git show`-> `git show HEAD`

Usually I don't use HEAD but use HEAD with a `~`
HEAD~1 or <<commit>>~1 means I want one commit before
I mostly use the ~ for 
`git show HEAD~2 # view a commit 2 commits before`
 or 
 `git checkout HEAD~1 <<fileName>> # fetch the file from the commit before` 


*git diff
	This commonly used to compare what I've changed since HEAD.
	NB: Un-staged files won't be visible, so it's a good practice to use `git status` when you are aware that new files has been added.
	
	- Additional commands
		git diff <<commit/branchName>> 
			- Used to view the diff between HEAD to a particular commit or branch
			- What you usually view in github PRs is a nicer view of PRBranch diff master.
		git diff <<commit/branchName>> <<fileName>>
			- You can also narrow down the diff to a particular file.
		git diff <<commit/branchName>> --stat
            - Shows a summary (affected files and # of line changes)

*git reset <<commitHash>>
	This is a command you use to put diffs from commitDiff and HEAD to be staged.
	This is useful when restting ADDED stages to STAGED.
	
	- Additional commands
		*git reset --hard
			When you want to completely reset back to HEAD. (all your progress will be lost!)
		***git reset <<commitHash>> --hard 
			When you want to modify your git tree as the particular commit (and its' past).


**git stash
	This is used to temporarily store your current diff to a stack within git.
	It is usually used when one has to switch branches quickly without the necessary commiting, due to a commit is premature.
	
	- NB
		In the explanation of git checkout you'll have to be aware of your diffs whenever you switch branches. Also it's easy to lose track on what you have stashed, so it's ideal to pop shortly right after you're done with the other branch.
	- Additional commands
		**git stash pop
			Pop the recent diff you have stashed. This may raise conflicts if the branch status when you stashed isn't identical when you popped.

*git status
	This is used to view all the UNTRACKED ADDED MODIFIED files at a given state.
	Mostly used to view UNTRACKED files
	

*git add <<filePath>>
	This is used when we want git to be aware of a file.
	As I've stated above, when a new file has been added, git is unaware of it.
	git add is the command to tell git to track this file.
	
	- Additional Commands
		git add -A 
			Add all files to be ADDED. (Excluding files inside .gitignore)

**git commit -am 
    Short for git commit --amend, this is used when I want to append a ADDED state to HEAD. This avoids from creating a separate commit b/c of a silly mistake (i.e. lint-fix or typos). You also have the ability to modify the commit name if you want.
	


***git cherry-pick <<CommitHash>>
	Largely used when you want to extract a particular commit from another branch.
	I prefer the git checkout <<fileName>> method, but sometimes I just want the diff of a particular commit to be applied to my current branch.
	
***git revert <<commitHash>>
    Used when I want to revert the changes of a particular commit.
    This is useful when I want to go back to state while maintaining my history.
    The usage is a bit tricky, as we want to do a LIFO order while trying to revert to a particular commit.
    
****git rebase <<branch>>
    Used when you want to pluck all your commits out of your current branch
    and apply your commits one by one on top of <<branch>>
    This finds the common commit between <<branch>> and HEAD (<<CC>>)
    Applies all commits of <<branch>> and then take all commits above <<CC>> in HEAD one by one.
    Similar concept with `git pull --rebase root master` but useful to do them locally.
    
    - NB: Until HEAD is complete you're inside a git rebase state until the diff of HEAD has been applied.
    - NB: I've witnessed/exprienced a lot of the time rebase being not properly applied, resulting a PR with 200 commits most of them being empty or one line changes. This usually occurs when one has several branches on top of each other, and all rebasing from origin master<IOM>(Initial origin master).
    This results all branches having a different uuid for the same commits (the commit name and diff are the same but the commit hash is different).
    So when one merges into master, and tries to rebase again, the common commit hash is <IOM> instead of the point where the second branch started off from the first branch.
    To avoid this nightmare, it's best when you have branches on top of each other to 
    1. git pull --rebase origin master # on the lowest/oldest branch<OB>
    2. git checkout <<branchOnTopOB>
    3. git rebase <OB>
    
    This will update the newest branch, with origin/master commits and maintain the common commit from <OB> and <branchOnTopOB>
    
    While in rebase state you can always do
    git rebase --abort
    When you've realized you've modified the commit incorrectly, and need to start over.
    
    
****git rebase -i <<commitHash>>
    VERY POWERFUL but takes a while to understand and utilize it fully.
    This brings up a git editor from HEAD to the particular commit.
    The order would be the top being the oldest and the bottom to the latest.
    
    NB: You will be in a git rebase state once you exit the editor until it has completed the stream (reached HEAD after all modifications).
    
    Inside this editor you are allowed to do the following
    - Delete a commit
        This can be done by simply removing the commit from the commit history.
        If there are files where future commits has been affected by this commit, this would cause a conflict.
        - Used when I remove a commit and then a reverted commit in a PR
        - Remove unnecessary commits from other people
        - Start with an initial commit where I modify configs to get the application working locally.
    - Squash a commit
        This can be done by replacing pick to s, where it would append all replaced commits to the one above. You can apply them to multiple commits, except the top.
        - Used when I'm cleaning up a PR where I have a bunch of debug or test commits.
    - edit a commit
        This can be done by replacing pick to e,
        This is used when we want to modify files on the fly.
        Once exiting the git editor, git will attempt to apply the changes one by one and stop at the commit you've decided to edit.
        In there you can make the necessary modifications and do an `git add -A` `git rebase --continue`
        This will modify the commit, and move forward with those changes.
        - Rarely used, but used to clean up a commit's own diff, which didn't have the intention of being part of.
        


================================

**3. Github submission related commands**

================================

*git remote -v
    Lists out the remote repositories associated.
    Usually they are github repos and forks.

*git push <remoteRepoName>> <<Branch name>>
	Command to upload your local branch on the remote repository <<remoteRepoName>>.
	
	-Additional commands
	git push <<remoteRepoName>> <<branchName>> -f
	    Force push and replace your current branch to remote.
	    The remote branch will not allow you to push an existing branch if the history has been modified.
	    With rebasing or ammending the commit history constantly get modified as we are constantly updating the base or modifying an existing commit.
	    Be cautious with this command, as you'll be replacing the remote branch entirely.


***git pull --rebase root master
	Pull master from remote, and apply the new commits on top.
	The difference between `git pull root master` and `git pull --rebase root master` is maintaining a cleaner git history. I'll elaborate below why I personally think --rebase is better than regular pull.

	
================================

**4. Handling with conflicts**

================================
	Conflicts frequently occurs when one cherry-pick, stash, pop, and git pull --rebase root master
	The conflicts happens when git does it's best to apply the commit but needs human interaction as commits has touched the same line number of the file.
	An example is given below:
```
++<<<<<<< 3a55eb2f4f6acb41405c10893cc2744570aa3297
++- (BOOL)application:(UIApplication *)app openURL:(NSURL *)url options:(NSDictionary<NSString *,id> *)options
++{
++ Some lines of code   
 + More code
 + additional code
 +}
 +
 +#pragma mark
++=======
++>>>>>>> introduce version2 of CTFBManager and implementation on appdelegate
```


This is interpreted as commit 3a55eb2f4 has modified the commit as above while introduce version2 of CTFBManager and implementation on appdelegate commit has an empty line instead.

If you are in rebase state you will have to apply the fixes
git add -A
and
git rebase --continue

================================

**5. why git pull --rebase**
 
================================

The main difference between the --rebase flag and regular pull is that
`git pull root master`

    creates a gigantic commit to pull in the changes

This mean when I have master commits as `a b c q`

and my current branch commits are `a b d e f`

When I pull root master the commits are `a b d c q e f P<merge commit>`

`git pull --rebase root master`
    
    stashes all commits not in master and apply them one by one.
    
This means when I have master commits as `a b c q`

and my current branch commits are `a b d e f`

The result after a rebase pull would be `a b c q d e f`

For regular pulls commits are layed in chronological order when they were created with an additional commit that handles the merge conflict.

This makes it difficult to figure out bugs or reset code history, as the PR commits are shuffled inside master.
With rebasing you can always ensure that the order of the PR has came in illustrates the commit history.

The downside of --rebase is, that it takes a lot of understanding of git to be applied correctly.
However, one of the benefits version control is to be easily rolled back, and without rebasing it makes reverting or going back to a certain state difficult.
