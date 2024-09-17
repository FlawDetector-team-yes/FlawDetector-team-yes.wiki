<details>
 <summary>
  <h2>
   09/02
  </h2>
 </summary>

### KEEP (유지)
**좋았던 점**, **배운 점, 성공적으로 수행한 것**, **긍정적인 경험**을 기록해요.
- 검사 페이지 관련해서 회의를 진행함.
  - 모달창을 어떻게 사용할 것인지? (모달창 사용의 범위)
    - 모달창에서는 상세한 progress 확인 / file menu에서는 아이콘으로 진행도 확인
      1. 모달창 닫기 눌렀을 경우 검사는 계속 진행된다고 안내
      2. 오른쪽 아래 버튼을 누를 경우 모달창 다시 띄우기 (analyzingFiles에 size 추가)
  - 뒤로가기 했을 경우 진행도 및 repo 정보가 유지되도록 로직을 어떻게 작성하면 좋을지?
    - analyzingFiles에 repo 정보 함께 보내기
- llm api 팀 코드에 합치기
- web worker 코드 합치기


### Problem (문제)
프로젝트 동안 발생한 **문제나 어려움**, **부족했던 점**을 기록해요.
- api 내에서 req.body로 받아오는 content가 readableStream으로 들어와 모든 result가 똑같이 적용되는 에러가 발생했다.
  
  > ![readableStream 문제 발생](https://github.com/user-attachments/assets/af5a8409-aa09-468e-9c04-18710728a466)
  - 이를 해결하기 위해 아래를 참고하여 코드를 수정하였음.

    > ![readableStream 문제 해결 방법 1](https://github.com/user-attachments/assets/2055dc60-518d-43f1-b98d-e90bb940de17)
    
    > <img width="300" alt="readableStream 해결 방법 2" src="https://github.com/user-attachments/assets/46387b59-1ed7-40b4-91a1-eb6e4ee5545e">
    
  - 아래와 같이 코드를 수정하여 해결함.

    > ![readableStream 해결 방법 3](https://github.com/user-attachments/assets/33fd6106-794a-42a1-82f1-1d3637d7087a)


### Try (시도)
- 모달에 progress bar 연결하기
</details>

<details>
 <summary>
  <h2>
   09/03
  </h2>
 </summary>

### KEEP (유지)
**좋았던 점**, **배운 점, 성공적으로 수행한 것**, **긍정적인 경험**을 기록해요.
- 검사 진행도 모달에 web worker 코드 연결
- progress bar 반영 및 검사 진행도 모달 디자인 수정
- analyzeFiles 스키마 수정, resultData 스키마 수정
- 모달 제어를 위해 오른쪽 아래 보라색 버튼 만들고 모달 로직 연결
  - 보라색 버튼에 rotate 애니메이션 추가
  - AnalyzeWrapper에 `analyzeFiles.length !== 0 && [보라색 버튼]` 이런 로직을 추가하여 검사 중인 파일이 있을 경우에만 버튼이 뜨도록 함.
- 현재 step을 저장할 수 있도록 currentStep analyzeStore에 저장
- 검사 준비 -> 검사 중 -> 검사 완료 흐름 구현
- 검사 중단 로직 추가


### Problem (문제)
프로젝트 동안 발생한 **문제나 어려움**, **부족했던 점**을 기록해요.
- 검사 중단 시 worker가 멈추지 않음. 
  - 잠깐 멈췄다가 다시 살아남
  - 리랜더링이 되지 않아 발생한 이슈
    - useState에 담아서 해결

### Try (시도)
- toast 구현
- 파일 메뉴 안 검사 진행도 indicator 추가
</details>

<details>
 <summary>
  <h2>
   09/04
  </h2>
 </summary>

### KEEP (유지)
**좋았던 점**, **배운 점, 성공적으로 수행한 것**, **긍정적인 경험**을 기록해요.
- 파일 메뉴 안 indicator 구현
- 전체 진행도를 점검함


### Problem (문제)
프로젝트 동안 발생한 **문제나 어려움**, **부족했던 점**을 기록해요.
- code editor로 CodeMirror를 사용하고 있는데 패키지 버전 충돌로 인해 theme이 적용되지 않는 오류가 발생했음
  - pull 받고 바로 `npm install` 해주었더니 패키지 버전이 원하는대로 설치되지 않았음

### Try (시도)
- toast 구현
</details>

<details>
 <summary>
  <h2>
   09/05
  </h2>
 </summary>

### KEEP (유지)
**좋았던 점**, **배운 점, 성공적으로 수행한 것**, **긍정적인 경험**을 기록해요.
- 하늘님이 찾아주신 Sonner를 사용하여 toast를 구현함
- 검사 결과 스키마 수정 및 반영
- resultData 검사 결과 저장 로직 수정


### Problem (문제)
프로젝트 동안 발생한 **문제나 어려움**, **부족했던 점**을 기록해요.
- react-toast를 사용하여 구현하려 했는데 next.js와 호환성 문제가 있어 Sonner를 사용하게 되었다.
- toast를 구현하며 CodeViewer의 안쪽에 아래와 같이 구현하길 원함.
  
  > <img width="400" alt="sonner toast" src="https://github.com/user-attachments/assets/dd996e1f-3a1e-4e4b-87d0-4d9c08d2f579"/>
  - toast가 전체 페이지를 기준으로 구성되므로 z-index, relative, absolute 요소를 사용하여 구성함
  - CodeViewer의 height를 파일 사이드바 height에 맞추기 위해 useRef를 통해 파일 사이드바 height를 구해서 해당 크기로 지정해줌

### Try (시도)
- 저장된 fireStore 결과 데이터 불러오기
</details>

<details>
 <summary>
  <h2>
   09/06
  </h2>
 </summary>

### KEEP (유지)
**좋았던 점**, **배운 점, 성공적으로 수행한 것**, **긍정적인 경험**을 기록해요.
- 검사 중지 로직 오류 수정
- fireStore 검사 결과 저장
- OpenModalBtn, ToastBox 위치 수정
  - useRef 사용해서 code 부분 크기 참조
- 코드 부분 전체 크기 수정
  - useRef 사용해서 FileSideBar 크기 참조
- 검사 페이지 toast -> 검사 결과 페이지로 이동하는 링크 추가
- 마이페이지 컴포넌트 분리
  - server component, client component 구분하기 위해 분리함
- 로그아웃 버튼 -> 회원 탈퇴 버튼으로 UI 수정
- 회원 탈퇴 로직 추가


### Problem (문제)
프로젝트 동안 발생한 **문제나 어려움**, **부족했던 점**을 기록해요.
#### ▫️ Worker 배열 저장에 useState 사용
- 상황 1: 모달이 켜지면 검사 시작 - 검사 중지 로직을 차례로 실행함.
  - 검사 중지 로직 잘 실행됨. (✅)
- 상황 2: 모달이 켜지면 검사 시작 - 닫기 - 검사 중지 로직을 차례로 실행함.
  - 검사 중지 로직이 실행되지 않음. (🔺)
- 이는  worker를 배열에 저장했을 경우, useState를 사용하면 모달 컴포넌트가 언마운트 될 때 worker들의 state가 초기화 되는 문제이다.
- 따라서, zustand를 사용하여 전역에서 상태관리를 해줘야한다.

#### ▫️ Worker  배열 저장에 Zustand store 사용
- worker를 제거할 때, 아래 코드를 사용
  ```ts
    removeWorkers: () => void;
  ```
  - worker 배열의 상태가 동기화 되지 않는 오류가 발생 (🔺)
- 제거 로직을 다음과 같이 수정하여 worker를 깨끗하게 중지함. (✅)
  ```ts
    clearWorkers: () => {
      get().workers.forEach((worker) => worker.terminate());
      set({ workers: [] });
    },
  ``` 

### Try (시도)
- 결과 불러오기
</details>
