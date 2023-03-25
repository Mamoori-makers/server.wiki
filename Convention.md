# Convention

## Branch Strategy
- git-flow 전략 사용
<img width="500" alt="git flow strategy" src="https://user-images.githubusercontent.com/52817735/227705139-998c0616-469c-48f4-984e-71e362c37514.png">

```
master: 사용자에게 배포 가능한 상태만 관리하는 브랜치. release 이력 관리하기 위해 사용
develop: 다음 출시 버전을 개발하는 브랜치
feature: 기능을 개발하는 브랜치
    - feature/{이슈번호}-{기능이름}
    ex) feature/login
release: 이번 출시 버전을 준비하는 브랜치
    - release-{버전}
hotfix: 출시 버전에서 발생한 버그를 수정하는 브랜치
    - hotfix-{버전}
```

## Commit Convention
| 태그                  | 설명                                                                      |
| --------------------- | ------------------------------------------------------------------------- |
| `Feat: `             | 새로운 기능을 추가할 경우                                                 |
| `Fix: `              | 버그를 고친 경우                                                          |
| `Design: `           | CSS 등 사용자 UI 디자인 변경                                              |
| `!BREAKING CHANGE: ` | 커다란 API 변경의 경우                                                    |
| `!HOTFIX: `          | 급하게 치명적인 버그를 고쳐야하는 경우                                    |
| `Style: `            | 코드 포맷 변경, 세미 콜론 누락, 코드 수정이 없는 경우                     |
| `Refactor: `         | 프로덕션 코드 리팩토링                                                    |
| `Comment: `          | 필요한 주석 추가 및 변경                                                  |
| `Docs: `             | 문서를 수정한 경우                                                        |
| `Test: `             | 테스트 추가, 테스트 리팩토링(프로덕션 코드 변경 X)                        |
| `Chore: `            | 빌드 테스트 업데이트, 패키지 매니저를 설정하는 경우(프로덕션 코드 변경 X) |
| `Rename: `           | 파일 혹은 폴더명을 수정하거나 옮기는 작업만인 경우                        |
| `Remove: `           | 파일을 삭제하는 작업만 수행한 경우                                        |

## PR, Issue Convention
### Issue Template
```
### Description
> 이슈에 대한 설명을 적어주세요.

### Progress
- [ ] 할 일을 적어주세요.
- [ ] 할 일을 적어주세요.
- [ ] 할 일을 적어주세요.
```

### PR Template
```
### PR 타입(하나 이상의 PR 타입을 선택해주세요)
- [ ] 기능 추가
- [ ] 기능 삭제
- [ ] 버그 수정
- [ ] 의존성, 환경 변수, 빌드 관련 코드 업데이트

### 반영 브랜치
ex) feat/19/login -> dev

### 변경 사항
ex) 로그인 시, 구글 소셜 로그인 기능을 추가했습니다.

### 테스트 결과
ex) 베이스 브랜치에 포함되기 위한 코드는 모두 정상적으로 동작해야 합니다. 결과물에 대한 스크린샷, GIF, 혹은 라이브 데모가 가능하도록 샘플API를 첨부할 수도 있습니다.

### Issue
ex) resolved: #1
```