# Git 관련 컨벤션

### 브랜치 종류
|브랜치|역할|규칙|
|------|---|---|
|main|배포 브랜치|- 삭제하지 않는다. <br> - 사용자에게 배포될 버전을 관리한다. <br> - develop 브랜치가 머지될 브랜치이다.|
|hotfix|버그 수정 브랜치|- 배포된 버전에서 발생한 버그를 담당한다. <br> - main, develop으로 둘 다 머지된다. <br> - 현재 개발중인 기능과 연관된 사항이라면, 해당 feature 브랜치로도 머지된다. <br> - 브랜치 이름은 hotfix/{이슈번호}-{기능 내용}으로 한다. <br> ex. hotfix/123-pagination|
|develop|개발 브랜치|- 삭제하지 않는다. <br> - feature 브랜치가 머지될 브랜치이다.|
|feature|기능 구현 브랜치|- 브랜치 이름은 {분야}/feature/{이슈번호}-{기능이름}으로 한다. <br> ex1) fe/feature/123-pagination <br> ex2) be/feature/123-pagination|

### Merge 규칙
- develop -> main 브랜치로의 Merge는 `일반 Merge`로 한다.
- feature -> develop 브랜치로의 Merge는 `Squash and Merge`로 한다.

### Pull Request 규칙
- 모든 Pull Request명은 이슈명과 동일하게 한다.

### 커밋 메세지 규칙
- 커밋 메세지는 Angular JS 컨벤션을 따른다.
- [Angular JS Commit Convention](https://gist.github.com/stephenparish/9941e89d80e2bc58a153)

<br><br>

# 기타 브랜치 관리 전략
- 티켓 단위로 이슈를 생성하고 해당 이슈에 대한 feature 브랜치를 생성한 뒤 로컬에서 checkout 하여 작업을 진행한다.
- 개발 완료 후 PR을 develop 브랜치로 squash and merge 방식을 사용해 PR을 merge 한다.

<br>

- 기본 브랜치는 develop으로 설정
- 최소 한 명 이상 코드리뷰 및 approve 달성 시 develop 브랜치 merge 허용
- main 브랜치 배포 시 대원님 appeove 필수
