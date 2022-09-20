1. 팀장이 대표로 repo 생성 후 팀원이 해당 repo를 각자의 local 환경으로 clone합니다.
   - 각자 branch 생성하여 switch한 뒤 작업
    ```bash
    예) git switch -c login-#3
    ```
   - issue 수행 후 작업 브랜치 이름으로 push 합니다.
    ```bash
    git push origin {작업브랜치명}
    ```
    
2. 브랜치 만들기 기준
    - 기능/작업별로 브랜치 만들기 (`기능이름-#이슈번호`)  
    ```bash
     ex) login-#3
    ```
     
3. 작업물 서버에 배포


기타) test 브랜치