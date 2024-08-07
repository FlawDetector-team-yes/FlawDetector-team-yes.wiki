
![ezgif com-animated-gif-maker](https://github.com/user-attachments/assets/6de35cad-e7dd-45e0-9f16-bd6713152d1d)


<h2>🗂기술스택</h2>

<img width="756" alt="개발 스택" src="https://github.com/user-attachments/assets/fb1f9283-8e60-4bb5-9f5f-6b1086a9d2c1">



<h2>🗣컨벤션</h2>
<details>
<summary><h3>1️⃣&nbsp;git</h3></summary>
<details>
<summary><strong>✅&nbsp;&nbsp;커밋유형지정</strong></summary>

커밋 유형 | 의미
-- | --
Feat | 새로운 기능 추가
Fix | 버그 수정
Docs | 문서 수정
Style | 코드 formatting, 세미콜론 누락, 코드 자체의 변경이 없는 경우
Refactor | 코드 리팩토링
Test | 테스트 코드, 리팩토링 테스트 코드 추가
Chore | 패키지 매니저 수정, 그 외 기타 수정 ex) .gitignore
Design | CSS 등 사용자 UI 디자인 변경
Comment | 필요한 주석 추가 및 변경
Rename | 파일 또는 폴더 명을 수정하거나 옮기는 작업만인 경우
Remove | 파일을 삭제하는 작업만 수행한 경우
!BREAKING CHANGE | 커다란 API 변경의 경우
!HOTFIX | 급하게 치명적인 버그를 고쳐야 하는 경우
  |  


<!-- notionvc: ab5ffec2-2d90-412d-a20e-9ebcb228fb3e -->

### 제목과 본문을 빈행으로 분리

- 커밋 유형 이후 제목과 본문은 한글로 작성하여 내용이 잘 전달될 수 있도록 할 것
- 본문에는 변경한 내용과 이유 설명 (어떻게보다는 무엇 & 왜를 설명)

### 제목 첫 글자는 대문자로, 끝에는 `.` 금지

### 여러가지 항목이 있다면 글머리 기호를 통해 가독성 높이기

```
- 변경 내용 1
- 변경 내용 2
- 변경 내용 3
```

### git add . 금지

- 커밋 유형은 영어 대문자로 작성하기

</details>


<details>
<summary><strong>✅&nbsp;&nbsp;커밋메세지지정</strong></summary>

<br>
<strong>제목은 영문 기준 50자 이내로 할 것</strong>
<br>
<br>
<strong>자신의 코드가 직관적으로 바로 파악할 수 있다고 생각하지 말자</strong>

### 🖤 깃 이슈 커밋메시지 예시



- 이슈 커밋 컨벤션 [ branch / commit ]

```tsx
Feat : #이슈번호 커밋내용
```

![image](https://github.com/user-attachments/assets/ce933c4c-b6c6-406e-b90a-fb1422775abf)
</details>
<details>
<summary><strong>❗️&nbsp;&nbsp;사례 및 방법</strong></summary>

### 🖤 규칙에 맞는 좋은 커밋메시지를 작성해야 하는 이유

- 팀원과의 소통
- 편리하게 과거 추적 가능
- 나중에 실무에서 익숙해지기 위해

<aside>
<strong>안지킨 사례</strong>

![Untitled (2)](https://github.com/user-attachments/assets/6ca9eb9e-26df-4d13-968e-bf9c26b39dd1)



</aside>

<aside>
<strong>지킨 사례</strong>

![Untitled (1)](https://github.com/user-attachments/assets/3d386934-675f-4d70-91cb-f69a9a7f6195)

</aside>

### 🖤 한 커밋에는 한 가지 문제만!

- 추적 가능하게 유지해주기
- 너무 많은 문제를 한 커밋에 담으면 추적하기 어렵다.

### 🖤 CLI에서 커밋 메시지 여러 줄로 작성하는 방법

<aside>
✅ **쌍따옴표를 닫지 말고 개행하며 작성 → 다 작성한 후에 쌍따옴표를 닫으면 작성 완료**

```bash
git commit -m "FEAT: 회원가입 기능 추가

- 회원가입 기능 추가"
```

![Untitled](https://github.com/user-attachments/assets/b2925275-e4b9-4af4-9109-25f9af4cd8b1)


</aside>
</details>
</details>
<details>
<summary><h3>2️⃣&nbsp;cord</h3></summary>

<br>
<h3>✅ 코드 컨벤션이 필요한 이유</h3>

- 팀원끼리 코드를 공유하기 때문에 일관성있는 코드를 작성하면 서로 이해하기 쉽다.
- 나중에 입사 지원 시 프로젝트를 하며 코드 컨벤션을 만들어 진행했다고 하면 협업 면에서 유리하게 작용할 수 있다.

<br>


![image](https://github.com/user-attachments/assets/365d37cc-0b1b-464f-9ff1-04812575a864)

![image](https://github.com/user-attachments/assets/2c583755-fa31-4dac-86b1-7c988dd36074)

![image](https://github.com/user-attachments/assets/26407c60-78b9-4f26-ae0e-e49677420be7)

![image](https://github.com/user-attachments/assets/6c1c71c7-63de-4979-9254-c3c7b7de220f)
    
</details>

<details>
<summary><h3>3️⃣&nbsp;Branch Naming</h3></summary>

<h3>브랜치 네이밍의 중요성</h3>

- **명확성**: 브랜치 이름만 보고도 해당 브랜치의 목적을 쉽게 이해할 수 있습니다.
- **협업 효율성**: 일관된 네이밍 규칙은 팀원들 간의 커뮤니케이션을 원활하게 합니다.
- **자동화 도구 통합**: CI/CD 파이프라인 등 자동화 도구와의 통합 시 일관된 네이밍 규칙은 필수적입니다.

![image](https://github.com/user-attachments/assets/66fc7b57-7a7c-42aa-9961-2b94fc4b21eb)

![image](https://github.com/user-attachments/assets/f15027cd-49f0-4017-b19e-5cff42d65ce1)
</details>

<details>
<summary><h3>4️⃣&nbsp;git issue</h3></summary>

- 담당자(Assignees)를 명시 할 것
- Task list 기능을 적극 활용할 것
- 기능에 관련된 Issue라면 Github Project와 PR과 연동하여 진행상황을 공유할 것

![image](https://github.com/user-attachments/assets/9199a10b-06d9-45e5-8173-9ea6c5df3678)
</details>

<details>
<summary><h3>5️⃣&nbsp;git git PR</h3></summary>

![image](https://github.com/user-attachments/assets/57dca192-2e02-4c8c-9a77-2e4fe1b1a94e)
</details>