## 1. 이슈 생성

### Feature 템플릿
- **제목 네이밍**: `✨ [FEATURE] Where What`  
  예시: `✨ [FEATURE] 홈 메인화면 UI 구현`

```markup
## :sparkles: 어떤 기능인가요?

> 추가하려는 기능에 대해 간결하게 설명해주세요 (혹은 구현하려는 화면 피그마 사진 업로드)

## :memo: 작업 상세 내용

- [ ] TODO
- [ ] TODO
- [ ] TODO

## :globe_with_meridians: 참고할만한 자료(선택)
```

### Discussion 템플릿
- **제목 네이밍**: `💡 [DISCUSSION] what`  
  예시: `✨ [DISCUSSION] 이미지 라이브러리로 무엇을 사용하면 좋을까? (Coil vs Glide)`

```makrup
## :sparkles: 어떤 논의인가요?

## :memo: 논의에 대한 의견을 작성해주세요

```

## 2. 브랜치 생성
- **브랜치 네이밍 규칙**: `유형/#번호-what`
  - **유형(type)**: `feature`, `fix`, `refactor`, `hotfix`
  - **예시**:
    - `feature/#1-home-ui`
    - `fix/#2-login-bug`
    - `refactor/#3-api-structure`
    - `hotfix/#4-crash-fix`

## 3. 작업 완료 후 PR 작성
```makrup
## PR 작성 전 체크 리스트 (PR 생성 시 해당 항목은 삭제 후 올려주세요!)

- merge 브랜치 확인할 것. **main으로 보내면 안 됨 :x:**
- PR 제목: `깃모지 [태그] #{이슈 번호}: {내용}`
  - 예: `✨[FEAT] #20: 로그인 기능 구현`

`close #{이슈 번호}`를 사용하면 PR이 merge되면 해당 이슈가 자동으로 닫힙니다.

## 연관된 이슈

> 예) #이슈번호, #이슈번호

## 📝 작업 내용

> 이번 PR에서 작업한 내용을 간략히 설명해주세요 (이미지 첨부 가능)

### 📸 스크린샷 (선택)

## 💬 리뷰 요구사항(선택)

> 리뷰어가 특별히 봐주었으면 하는 부분이 있다면 작성해주세요
>
> 예) 메서드 XXX의 이름을 더 잘 짓고 싶은데 혹시 좋은 명칭이 있을까요?
```
