## 예약어 #을 * 로 바꿔주는 명령어

- commit 메시지 앞에 #을 사용하기 위해 변경
- `git commit -m` 명령어를 통해 메시지를 입력할 경우 필요 없음
- `--global`옵션을 붙이면 전역으로 설정, 지우면 해당 프로젝트에서만 설정

  ```bash
  git config --global core.commentChar *
  ```

## `#이슈번호 conf: 메시지 - 내용`  
    
  ```bash
  git commit 
    
  #이슈번호 conf: 메시지 - 내용 
    
  git commit -m "#이슈번호 conf: 메시지 - 내용"
  ```
- `-` 사용
- 한글
- 예시  
  ```bash
  #3 feat: 로그인 기능 구현
  ```
        
## 컨벤션  

- `docs` : 문서 작업 (README.md)
- `feat` : 새로운 기능 구현
   - 최소 단위
- `conf` : 설정 파일 관련
   - 패키지, 라이브러리 추가
- `asset` : 이미지 소스 추가
- `design` : css 작업
- `rename` : 파일 명 | 디렉토리 변경
- `remove` : 파일 삭제
- `chore` :  주석 변경/삭제 및 기타
    
---
    
- `refactor` : 코드 리팩토링 (성능, 가독성)
   - 의미나 동작에 영향을 주지 않는 상태에서 가독성, 재사용성 또는 구조를 개선하기 위해 현재 코드를 재작성하는 것
- `fix` : 버그를 고친 경우
- `hotfix` : 치명적인 버그 수정
   - 의논 후 담당 1명을 정해서 처리
   - 의도치 않은 에러 수정
- `!BreakingChange` : 커다란 API의 변경
- `test` : 테스트 관련