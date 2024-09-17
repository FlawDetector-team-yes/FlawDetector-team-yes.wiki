<details>
 <summary>
  <h2>
   09/09
  </h2>
 </summary>

### KEEP (유지)
**좋았던 점**, **배운 점, 성공적으로 수행한 것**, **긍정적인 경험**을 기록해요.
- reposState store 등록
- analyzeFileResult 스키마 수정
- 검사 결과 저장 후, 모달 부분 UI 처리 구상 (2번 채택 ✅)
    1. “저장하기” 버튼을 누르면 모달 창 사라지고 현재 상태 유지
        a. 모달 창 currentStep을 select로 변경
            1. toast 창을 통한 결과 페이지 접근이 애매해짐. (finish 상태에서 보임)
    2. “저장하기” 버튼을 누르면 모달 창 currentStep을 save로 변경 (✅)  
        a. “확인” 버튼 누르면 analyzeFiles, selectedAllFiles 초기화
        b. 모달 창 text 밑 디자인을 변경
            1.  text = “검사 결과가 저장되었습니다. 확인 버튼을 눌러주세요.”
            2. next 버튼 = “확인”
        c. toast UI 변경
            1. text = “검사 결과가 저장되었습니다.”
            2. button = “저장된 검사 결과 보러가기”
- saveTime store 등록
  - reposState, analyzeFileResult -> Promise.all 이후 currentStep 업데이트 될 때 함께 업데이트 되도록 로직 수정
- 검사 결과 페이지 이동 라우팅 수정

### Problem (문제)
프로젝트 동안 발생한 **문제나 어려움**, **부족했던 점**을 기록해요.
- X

### Try (시도)
- selectedResFile store에 따로 만들어서 검사 결과 구성해야할지
</details>

<details>
 <summary>
  <h2>
   09/10
  </h2>
 </summary>

### KEEP (유지)
**좋았던 점**, **배운 점, 성공적으로 수행한 것**, **긍정적인 경험**을 기록해요.
- 검사 결과 페이지 UI 수정
    - 검사 결과 페이지 진입 후, 결과에 맞는 파일 이름 sidebar 적용
        - 사이드 바에 파일 클릭 시 아이콘 넣어주기
    - 검사 페이지로 이동 버튼 추가
    - Infobox type 별로 불러울 수 있게 UI 수정
        - securityRes - 빨간색 배경
        - suggestRes - 노란색 배경
        - 결과 infobox CodeViewer 사용해서 코드 넣기
        - line 값에 맞는 부분에 빨간색 줄로 강조 표시 추가하기
- 검사 결과 code 불러오기
    - CodeViewer 따로 구성 -> ResCodeViewer
- 검사 결과 숫자 뜨는 부분 추가
    - = StateItem 사용
    - securityRes 배열 갯수 = 검출된 취약점 갯수
    - suggestRes 배열 갯수 = 수정 제안 갯수
    

### Problem (문제)
프로젝트 동안 발생한 **문제나 어려움**, **부족했던 점**을 기록해요.
- 사이드 바에 파일 클릭 시 아이콘 넣어줄 때 useState 사용하여 구성했는데 로직이 꼬여서 클릭했을 때 클릭된 UI 표시가 안됨.
- 통계 부분 문제없음을 어떻게 구현할지 고민이 됨.

### Try (시도)
- 데이터 가져와서 넣어주기
</details>

<details>
 <summary>
  <h2>
   09/11
  </h2>
 </summary>

### KEEP (유지)
**좋았던 점**, **배운 점, 성공적으로 수행한 것**, **긍정적인 경험**을 기록해요.
- 검사 결과 페이지 퍼블리싱 및 기능 초안 작성 완료
- 지금까지의 페이지 결과 PR 하기
- fireStore를 통해 받아온 데이터를 예쁘게 보여주기
  - llama 메세지 수정해서 데이터 받아옴.

### Problem (문제)
프로젝트 동안 발생한 **문제나 어려움**, **부족했던 점**을 기록해요.
- 메세지 재수정 해야할거 같음 -> suggestRes code 부분이 이상하게 들어옴
  - 정규식을 통해서 받아옴에도 불구하고 code 부분에 개행 문자가 들어옴
    - string 값으로 들어와서 개행문자가 붙음. -> 파싱해줘야 함.


### Try (시도)
- 결과 데이터 파싱해주기
</details>

<details>
 <summary>
  <h2>
   09/12
  </h2>
 </summary>

### KEEP (유지)
**좋았던 점**, **배운 점, 성공적으로 수행한 것**, **긍정적인 경험**을 기록해요.
- PR merge하기
- 페이지 합치기 및 중간 발표 준비하기


### Problem (문제)
프로젝트 동안 발생한 **문제나 어려움**, **부족했던 점**을 기록해요.
- llama 테스트 결과가 빈 값일 경우 securityRes, suggestRes의 length가 0이라 데이터가 뜨지 않음.
  - 우선 dummyData를 사용해 구성해둠.
  - 추후에 이를 처리할 예정
- 제대로 된 line 값 받아오기
  - 현재의 line 값은 수정되어야 할 부분의 line 값이 아님.

### Try (시도)
- 에러 메시지 핸들링
- line 값 제대로 받아오기
</details>

<details>
 <summary>
  <h2>
   09/13
  </h2>
 </summary>

### KEEP (유지)
**좋았던 점**, **배운 점, 성공적으로 수행한 것**, **긍정적인 경험**을 기록해요.
- none

### Problem (문제)
프로젝트 동안 발생한 **문제나 어려움**, **부족했던 점**을 기록해요.
- none

### Try (시도)
- none
</details>
