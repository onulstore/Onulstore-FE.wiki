# 규칙

## [🏷 브랜치 전략](https://github.com/onulstore/Onulstore-FE/wiki/Branch-%EA%B7%9C%EC%B9%99)

## [🚨 Commit Convention](https://github.com/onulstore/Onulstore-FE/wiki/Commit-%EA%B7%9C%EC%B9%99)

## [🔥 PR 규칙](https://github.com/onulstore/Onulstore-FE/wiki/PR-%EA%B7%9C%EC%B9%99)

---
# 작업순서
## 🌟 단순.ver

1. 팀장님의 레포에서 `new issue` 생성 (Todo 개념)
2. 기능별 브랜치 생성 후 작업
3. add → commit → push 이후 깃헙의 pull request 메뉴에서 Compare & pull request 버튼 클릭
4. **“develop ⬅️  나의 브랜치”** 경로로  설정된것 확인(중요!)
5. pull request 템플릿 양식에 맞게 작성
6. 슬랙으로 팀원들에게 pull request 등록 공지

## 🤓 상세.ver
1. 팀장이 대표로 repo 생성 후 팀원이 해당 repo를 각자의 local 환경으로 clone합니다.

2. 해야할 작업이 생기면 팀장님의 레포에서 `new issue` 생성!
    - 생성한 이슈에서 `pojects`(칸반보드)를 설정합니다.
    
3.  `develop`에서 **파생**되는 **기능별** 브랜치를 새로 만들어서 작업합니다.
    - main, develop브랜치에 작업 ❌
    - `git switch -c 브랜치명` : 브랜치 생성 후 변경
    - Branch 이름 규칙: `기능이름-#이슈번호`
    
    ```bash
    예) git switch -c login-#3
    ```
    
4. 작업이 완료 된 후 `commit` 할 때 해당 이슈 번호같이 기입합니다.
    - `#이슈번호 conf: 메시지 - 내용`  

  >  **커밋메세지 작성 규칙**
  > - 컨벤션
  >     - `docs` : 문서 작업 ([README.md](http://readme.md/))
  >     - `feat` : 새로운 기능 구현
  >         - 최소 단위
  >     - `conf` : 설정 파일 관련
  >         - 패키지, 라이브러리 추가
  >     - `asset` : 이미지 소스 추가
  >     - `design` : css 작업
  >     - `rename` : 파일 명 | 디렉토리 변경
  >     - `remove` : 파일 삭제
  >     - `chore` :  주석 변경/삭제
  >     
  >     ---
  >     
  >     - `refactor` : 코드 리팩토링 (성능, 가독성)
  >         - 의미나 동작에 영향을 주지 않는 상태에서 가독성, 재사용성 또는 구조를 개선하기 위해 현재 코드를 재작성하는 것
  >     - `fix` : 버그를 고친 경우
  >     - `hotfix` : 치명적인 버그 수정
  >         - 의논 후 담당 1명을 정해서 처리
  >         - 의도치 않은 에러 수정
  >     - `!BreakingChange` : 커다란 API의 변경
  >     - `test` : 테스트 관련

    
5. 작업이 완료되면 작업한 브랜치 이름으로 push합니다.
    
    ```bash
    git push origin {작업브랜치명}
    ```
    

6. 깃헙 레포지토리에서  **develop** **⬅️ 작업한 브랜치**로 PR을 작성합니다. (🚨중요🚨)
    - PR 템플릿 양식에 맞게 작성합니다.
    - 만약 관련 이슈가 마무리 되었다면 직접 Close버튼을 눌러 닫아줍니다.
    - Pull Request 등록 후에 팀원들에게 슬랙으로 등록 공지를 합니다.
    - PR 내용을 확인한 다른 팀원들은 comment 작성 후 슬랙 공지에 아이콘으로 표시해줍니다.(예. ✅)
    - [PR규칙](https://github.com/onulstore/Onulstore-FE/wiki/PR-%EA%B7%9C%EC%B9%99) 참조!

7. 팀원들의 확인 메시지를 받고 PR을 올린 팀원은 `merge`를 진행합니다.
    - `merge`된 후 올린 팀원들은 슬랙으로 올린 공지문에 아이콘으로 표시해줍니다.(예. 🙌)
    - `merge`된 후 다른 팀원들은 업데이트된 **develop** 브랜치를 pull 받아 최신화를 유지합니다.
        
        ```bash
        git pull origin develop
        ```
        
    
8.  `pojects`(칸반보드)로 이동하여 작업한 이슈와 PR카드를 `Done` 으로 이동시킵니다.

## 참고자료

[TwoSpoon GitHub 템플릿](https://github.com/TeamCooks/TwoSpoon/tree/main/.github)

[https://www.notion.so/Front-End-bec7431cede14ea4afe842eb42ae9dea](https://www.notion.so/bec7431cede14ea4afe842eb42ae9dea)