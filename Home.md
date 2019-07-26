git 사용법 

1. 현재 원격 저장소 (깃헙)에 있는 코드를 가져와서 합친다.
git fetch --all
git merge origin/(푸시할 브랜치, 대부분 develop) *이 때 자신은 푸시할 브렌치와 동일한 로컬 브렌치에 있어야 함

2. 새로운 브렌치를 만들어서 거기에 체크아웃 한 상태로 작업을 진행한다. 
git checkout -b (새 브랜치 이름) (푸시할 브랜치)

3. 작업이 완료되면 다시 원격 저장소의 코드를 가져와서 합친다.
(작업 완료 후)
git fetch --all
git merge (origin/푸시할 브랜치)

4. 현재 작업중인 브랜치를 에드, 커밋, 푸시한다.
git add .
git commit -m "커밋메세지"
git push origin (새 브랜치 이름)

5. 풀 리퀘스트를 작성한다.
깃헙 코드란에서 초록색 버튼 풀리퀘 어찌구 눌러서 작성

6. 팀원의 허가가 떨어지면 현재 작업중인 브렌치와 원래 브랜치를 merge한다.
git checkout (푸시할 브랜치)
git merge (새 브랜치 이름)

7. 원래 브랜치를 push 한다.
git push origin (푸시할 브랜치)

8. 작업했던 로컬 브렌치를 지운다.
git branch -D (새 브랜치 이름)

9. 지운 로컬 브렌치를 push 한다.
git push origin :(새브랜치이름)
