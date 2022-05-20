## 📍 협업 룰

- 개발흐름을 끊지 않도록 모든 전달사항은 문서로 작성하고 Slack 으로 알리기
- 잘 모르는게 있을때 도움! 외치기
- 모르는게 있을땐: `이슈 생성` → `이슈 공유` → `줌에서 보기`
- PR
    - 이슈 하나 만들고 PR 날리기
    - 작게 자주 PR 날리는게 리뷰하기 좋다
    - PR 날리고 DM 보내기
    - PR 날리면 빌드할때 마다 swift lint 적용되도록 github Action 이 돌아간다 ⇒ fail 되지않았는지 체크
- PR Review
    - 팀원은 PR 리뷰를 최우선 사항으로 처리한다
    - 우선순위 이모지를 사용해 코멘트 달기
    
    ```
    - 🔴  P1: 꼭 반영해주세요
    - 🟡  P2: 웬만하면 반영해주세요.
    - 🔵  P3: 반영해도 좋고 그냥 넘어가도 좋습니다.
    ```

### ⏰ 시간표

- `10:00 ~ 10:30` 데일리 스크럼
- `10:30 ~ 12:30` 작업
- `12:30 ~ 2:00` 점심시간
- `2:00 ~ 6:00` 작업

## Convention
### Git branch & Git flow

```
release(default)
  |
  └── dev  
       |── feat-eddy
       |── feat-kai
       |── feat-rosa
```

- Local에서 각자 Branch를 따서 작업하고, origin에 push한 다음, dev 브랜치로 Pull Request하기
- Pull Request는 본인이 아닌 최소 1명의 코드 리뷰를 거친 다음 Merge하기
- Commit 메시지: `[#이슈 번호] [Commit keyword] : 내용`
- Branch 이름 형식: `feat-{이름} ex. feat-kai`

### Design

- draw.io를 사용해서 설계를 그리고 공유한다.
- 아키텍처 안의 역할 용어 (Entity, UseCase, Service) 등에 대해 얘기를 나누고 무슨 뜻인지 명확히 합의한다.

### Test

- 모든 객체의 Public interface에 대해서 테스트 케이스를 작성해야 한다.
- Github Action에서 테스트 통과해야만 PR 통과 가능
- SwiftLint를 설치하고, Build 시에 -fix 옵션 자동 수정되도록 설정한다.

### Folder Structure

- 기능단위로 폴더를 구분하며, `Model` / `View`/ `Controller` 로 구성된다

```
Root
  |
  └── Login
       |── Model
       |── View
       └── Controller
```
