## 규칙

[[브랜치 전략](https://www.notion.so/ede0287eb0b440a88a6fbc6002ba4d14)](https://www.notion.so/ede0287eb0b440a88a6fbc6002ba4d14)

[[Commit Convention](https://www.notion.so/Commit-Convention-8bf58134588b4101a78d359dc43860f3)](https://www.notion.so/Commit-Convention-8bf58134588b4101a78d359dc43860f3)

<aside>
💡 **PR 규칙**

- merge를 하기 전에는 “오류“가 없는지, “필요없는 파일“이 있는지 확인해주세요!
- merge를 할 땐 PR에서 동료들의 “확인” 커멘트를 받고 merge를 진행해주세요!
- PR을 작성할 때는 어떠한 작업을 했는지 대략적으로라도 세부내용을 작성해주세요!
- PR에서 디테일하게 피드백을 받고싶다면 `피드백 요청` 라벨을 달아주세요!
- 동료의 PR을 올라왔을 때 `피드백 요청` 라벨이 아니라면 가급적 빠른시일내로 간단하게 코드를 확인하고 “확인” 코멘트를 남겨주세요.
- 동료의 PR을 확일할 때는 동료의 코드에서 에러가 발생할수 있는 부분이 있는지 우선적으로 확인해주세요!
</aside>

## 🌟 단순.ver

1. 팀장님의 레포에서 `new issue` 생성 (Todo 개념)
2. 기능별 브랜치 생성 후 작업
3. add → commit → push 이후 깃헙의 pull request 메뉴에서 Compare & pull request 버튼 클릭
4. 버튼을 누르면 팀장님의 레포로 이동하게 된다.
5. **“develop ⬅️  나의 브랜치”** 경로로  설정된것 확인(중요!)
6. pull request 내용에 `solve #이슈번호` 로 이슈를 연결 후 작성
7. 슬랙으로 팀원들에게 pull request 등록 공지

## 🤓 상세.ver

1. 해야할 작업이 생기면 팀장님의 레포에서 `new issue` 생성!
    - 생성한 이슈에서 `pojects`(칸반보드)를 설정합니다.
    
2.  `develop`에서 **파생**되는 **기능별** 브랜치를 새로 만들어서 작업합니다.
    - main, develop브랜치에 작업 ❌
    - `git switch -c 브랜치명` : 브랜치 생성 후 변경
    - Branch 이름 규칙: `기능이름-#이슈번호`
    
    ```bash
    예) git switch -c login-#3
    ```
    
3. 작업이 완료 된 후 `commit` 할 때 해당 이슈 번호같이 기입합니다.
    - `#이슈번호 conf: 메시지 - 내용`
 **커밋메세지 작성 규칙**

- 컨벤션
    - `docs` : 문서 작업 ([README.md](http://readme.md/))
    - `feat` : 새로운 기능 구현
        - 최소 단위
    - `conf` : 설정 파일 관련
        - 패키지, 라이브러리 추가
    - `asset` : 이미지 소스 추가
    - `design` : css 작업
    - `rename` : 파일 명 | 디렉토리 변경
    - `remove` : 파일 삭제
    - `chore` :  주석 변경/삭제😎
    
    ---
    
    - `refactor` : 코드 리팩토링 (성능, 가독성)
        - 의미나 동작에 영향을 주지 않는 상태에서 가독성, 재사용성 또는 구조를 개선하기 위해 현재 코드를 재작성하는 것
    - `fix` : 버그를 고친 경우
    - `hotfix` : 치명적인 버그 수정
        - 의논 후 담당 1명을 정해서 처리
        - 의도치 않은 에러 수정
    - `!BreakingChange` : 커다란 API의 변경
    - `test` : 테스트 관련

    
4. 작업이 완료되면 팀장님의 레포지토리에서 `fork`한 내 레포의 주소로 push합니다.
    
    ```bash
    git push origin {작업브랜치명}
    ```
    

1. 깃헙 레포지토리에서  **develop** **⬅️ 작업한 브랜치**로 PR을 작성합니다. (🚨중요🚨)
    - PR 내용부분에 `solve #이슈번호` 로 이슈를 연결하고 작성합니다.
    - 만약 관련 이슈가 마무리 되었다면
    `- Closed #이슈번호` 를 작성하거나 (해당 PR이 Merge가 되면 연결된 이슈가 Closed됩니다.)
    직접 Close버튼을 눌러 닫아줍니다.
    - Pull Request 등록 후에 팀원들에게 슬랙으로 등록 공지를 합니다.
    - [[PR규칙](https://www.notion.so/Git-ae49c3a00c64494d8e017741debdfca5)](https://www.notion.so/Git-ae49c3a00c64494d8e017741debdfca5) 참조!

1. 팀원들의 확인 메시지를 받고 팀장님은 `merge`를 진행합니다.
    - `merge`된 후 다른 팀원들은 업데이트된 **develop** 브랜치를 pull 받아 최신화를 유지합니다.
    - 최초로 pull 받는다면 팀장님의 주소를 등록해야합니다.
        
        ```bash
        git remote add upstream {팀장님 주소}
        ```
        
    - upstream 등록 후 develop브랜치에서 pull 받습니다.
        
        ```bash
        git pull upstream develop
        ```
        
    
2.  `pojects`(칸반보드)로 이동하여 작업한 이슈와 PR카드를 `Done` 으로 이동시킵니다.

## 참고자료

[https://www.notion.so/Front-End-bec7431cede14ea4afe842eb42ae9dea](https://www.notion.so/bec7431cede14ea4afe842eb42ae9dea)

[](https://velog.io/@younoah/%EA%B9%83%ED%97%88%EB%B8%8C-%ED%98%91%EC%97%85)