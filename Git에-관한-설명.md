Git Document: https://git-scm.com

git에서 가장 많이 쓰는 요약본
*은 필수
**은 유용함
***은 git의 이해가 완벽히 필요함

코딩 시작하기 전에 알아야할 좋은 명령어
*git log
	과거의 commit들을 나열할때 쓰는 명령어 지금까지 어떠한 기록이 있는지 볼때 자주 사용한다

*git branch
	현재 기기에 있는 branch들을 나열할때 쓰는 명령어
	지금 어떤 branch에서 작업하고 있고, 기기에 있는 branch들이 어떤게 있는지 보여준다

	- 추가명령어
		git branch -D <<BranchName>> 
			기기에 있는 branch 를 지운다
		git branch -m '<<newBranchName>>' 
			현재에 있는 branch이름을 바꾸고 싶을때 쓴다


*git checkout <<branchName>>
	작업하고 싶은 branch를 바꾸고 싶을때 쓰는 명령어

	- 주석
		diff있는 상황에서 다른 브랜치으로 옮길때 현재 작업한걸 끌고 가거나 안된다는 명령어가 나오니, branch끼리 옮길때 염두해두고 git commit이랑 git stash를 알아두자작업하고 싶은 branch를 바꾸고 싶을때 쓰는 명령어
	- 추가 명령어
		git checkout -b '<<newBranchName>>' 
			현재에 있는 branch를 복사해서 newBranch으로 작업하고 싶을때 쓰는 명령어 현재 기기에 새로운 branch를 만들고 작업하는 branch를 그 branch로 바꾼다.

		git checkout <<commitHash>> 
			checkout이 branch에만 제한 되있지 않고 어떠한 commit으로도 가능하다, 허나 이 명령어 쓴 다음에는 checkout -b '<<newBranchName>>'을 해야 앞으로의 commit이 가능해진다

**git show
	가장 최신 commit에서 뭐가 바뀌었는지 확인할때 쓴다 형식은 diff랑 똑같이 나온다
	- 추가명령어
		git show <<commitHash>>
			<<commitHash>> 에서 뭐가 바뀌었는지 볼때 쓰인다

*git pull --rebase root master
	밑에서 더 상세히 설명하겠습니다.


코딩하고 있을때 필요한 명령어
*git diff
	최신 commit이랑 commit하기 이전에 차이점을 보여줄때 쓰여진다 설정에 따라 다르겠지만 초록색은 현재 작업하면서 입력한 코드들, 빨간색은 지운 코드들을 나타낸다 
	- 추가명령어
		commit끼리도 가능하다 git document이나 google참조


*git reset <<commitHash>>
	현재 바뀐거 유지하고 가장위에 있는 commit을 바꾸고 싶을때 쓰인다
	git reset 하고 바뀐 diff나 status를 볼때 유용하다
	- 추가명령어
		*git reset --hard
			현재 작업한걸 초기화 시키고 가장위 commit으로 돌아가고 싶을때 쓴다
		**git reset <<commitHash>> --hard 
			commitHash로 초기화 싶을때 쓰인다


**git stash
	현재 작업하고 있는 diff를 일시적으로 저장할때 쓰는 명령어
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


제출 할때 쓰는 명렁어
*git push origin <<Branch name>>
	여기서 origin는 github repository 이름이다
	commit들을 쌓고 이제 제출하고 master (또는 upstream)이랑 비교 하고 싶을때 우선 origin에 올려놓고 Pull Request 만드는 것이다.
	여기서 Pull Request는 새로운 commit들을 master에 집어 넣고 싶다고 제안하는거다, 코드 검토도 이뤄지고, 모든게 승인되고 수정되면 shipping.


*git pull --rebase root master
	git pull root master도 있지만 기본적으로 --rebase을 사용해야 나중에 master의 commit들이 더 깔끔하게 나열된다
	git rebase를 간단하게 설명하자면 현재에 있는 branch의 commit들을 root master의 최상위 commit 위에 순서대로 올려 놓는 것이다
	
	ex.) root master commit들이  a b p q 그리고 현재 branch commit들이 a b d e f 라 가정했을때 commit 순서들이 a b p q d e f 이렇게 나열된다

*Conflict에 대해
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