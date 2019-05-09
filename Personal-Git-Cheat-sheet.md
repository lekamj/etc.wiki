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
    ```sh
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

*git reset <<commitHash>>
	This is a command you use to put diffs from commitDiff and HEAD to be staged.
	This is useful when restting ADDED stages to STAGED.
	
	- Additional commands
		*git reset --hard
			When you want to completely reset back to HEAD. (all your progress will be lost!)
		***git reset <<commitHash>> --hard 
			When you want to modify your git tree as the particular commit (and its' past).


**git stash
	
	보통쓰임은 개인적으로 아직 commit하기 이르고, 다른 branch로 옮겨야할때 자주 쓴다.
	
	- 주석
		git checkout 부록을 확인하시면 작업중에 다른데로 옮기는데 조심해야하고 너무 남용하면 최신 stash가 무엇인지도 잊을 수 있으니 사용 자제하도록
	- 추가명령어
		git stash pop
			최근에 stash한걸 원상복귀 하고 싶을때 쓰인다, 이것도 stash했을때의 최근 commit이랑 일치하지 않으면 conflict나 안될 수도 있으니 염두해두도록

*git status
	현재 작업하고 있을때 더해지거나, 지워지거나, 바뀐 파일들을 나열할때 쓴다
	가끔씩 untrackedFile들이 있는지 확인하거나 어떠한 파일들을 건드렸는지 확인할때 쓴다

*git add <<filePath>>
	앞에서 얘기한 untracked file들을 추가를 하고싶을때 쓴다. 개발하는 환경에 따라 자동으로 해주는 소프트웨어들이 있지만 안되면 이 명령어로 현재 branch에 추가해야 그 파일에 diff이나 git 명령어가 사용 가능케된다.
	
	- 추가 명령어
		git add -A 
			현재 작업하고 있는 모든 파일들을 추가로 하고 싶을때 쓴다

*git commit -am '<<CommitName>>'
	commit을 등록할때 쓴다. 여기서 -m은 메세지 (commit 이름 등록), -a는 git에서 인식하는(git add 안했으면 인지 못하는) 수정한 모든 파일들 추가로 쓰인다
	
	- 추가 명령어
		**git commit --amend
			이전의 commit 이름을 수정하거나, git add -A 이후에 사용하면 commit이후 추가적으로 맨위에 있는 commit에 넣고 싶을때 쓰인다.


***git cherry-pick <<CommitHash>>
	어떠한 commit에서 변화된걸 뽑아서 쓰고 싶을때 자주 쓰인다, 어느 branch에 몇가지 코밋을 필요할때 자주 쓰인다
	안되거나 conflict도 일어날 수 있다

================================
**3. 제출 할때 쓰는 명렁어**
================================

*git push origin <<Branch name>>
	여기서 origin는 github repository 이름이다
	commit들을 쌓고 이제 제출하고 master (또는 upstream)이랑 비교 하고 싶을때 우선 origin에 올려놓고 Pull Request 만드는 것이다.
	여기서 Pull Request는 새로운 commit들을 master에 집어 넣고 싶다고 제안하는거다, 코드 검토도 이뤄지고, 모든게 승인되고 수정되면 shipping.


*git pull --rebase root master
	git pull root master도 있지만 기본적으로 --rebase을 사용해야 나중에 master의 commit들이 더 깔끔하게 나열된다
	git rebase를 간단하게 설명하자면 현재에 있는 branch의 commit들을 root master의 최상위 commit 위에 순서대로 올려 놓는 것이다
	
	ex.) root master commit들이  a b p q 그리고 현재 branch commit들이 a b d e f 라 가정했을때 commit 순서들이 a b p q d e f 이렇게 나열된다

**4. Conflict에 대해**
	Cherry-pick, stash pop, 그리고 git pull --rebase root master 할때 같은 파일 같은 줄을 만졌을 경우에 생긴다

++<<<<<<< 3a55eb2f4f6acb41405c10893cc2744570aa3297
++- (BOOL)application:(UIApplication *)app openURL:(NSURL *)url options:(NSDictionary<NSString *,id> *)options
++{
++    
 +    
 +    
 +}
 +
 +#pragma mark
++=======
++>>>>>>> introduce version2 of CTFBManager and implementation on appdelegate

이런 형식으로 나오는데
이말은 즉 commit 3a55eb2f4에서는 이줄을 이렇게 수정했고
올리려는 introduce version2 of CTFBManager and implementation on appdelegate commit은 이렇게 나타났으니
어느게 결정해달라고 하는 것이다. rebase 중이라면 수정후 
git add -A
git rebase --continue
하고 진행할 것.

rebase 도중에 막히거나 틀리게 했으면 
git rebase --abort
하면 rebase하던걸 중단하고 branch를 rebase 진행을 없애고 원상복귀 시킨다.
