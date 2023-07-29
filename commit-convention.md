<br>

# 1. Commit 메시지 구조
```
type(옵션): [#issueNumber - ]Subject  // -> 제목

body(옵션) //  -> 본문 

footer(옵션) // -> 꼬리말
```

- type: 어떤 의도로 커밋했는지를 type에 명시
- subject:최대 50글자가 넘지 않기. 마침표 찍지 않기. 영문으로 표기하는 경우 동사(원형)를 가장 앞에 두고 첫 글자는 대문자로 표기합니다. 
- body: 긴 설명이 필요한 경우에 작성. 최대 75자를 넘기지 않기. 어떻게가 아닌 무엇을 왜 했는지를 작성.
- footer: * issue tracker ID를 명시하고 싶은 경우에 작성합니다.

<br>

<br>

# 2. Commit Type

Type | 설명
-- | --
Add | 새로운 파일 추가
Modify | 코드 수정
Design | CSS 등 사용자 UI 디자인 변경
Feat | JavaScript에서 새로운 기능 추가
Fix | 버그를 고친 경우
Refactor | 프로덕션 코드 리팩토링
Comment | 필요한 주석 추가 및 변경
Docs | 리드미를 수정한 경우
Rename | 파일 혹은 폴더명을 수정하거나 옮기는 작업만인 경우
Remove | 파일을 삭제하는 작업만 수행한 경우

<br>

```
ex)
Modify: main.js

- 함수 추가
- 아무거나

#13 진행중
```