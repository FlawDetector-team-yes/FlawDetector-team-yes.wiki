## 4주차 회고
### KEEP (유지)
- puppeteer, selenium 중 기술 선택을 하는 이유를 찾았는데 다른 기술 선택에서도 생각을 하며 개발하자.
- 사소하지만 pull 후 npm i 잊지 않는 습관을 유지하자
- 크롤링 방법 학습


### Problem (문제)
- Unknown 에러, 청크오류 등이 발생
- SPA 로 만들어진 페이지이므로 크롤링에 어려움 발생
- 크롤링 하려는 페이지가 뒤로가기 시 일정하지 않고 다른 페이지로 이동하는 이

### Try (시도)
- svg 파일을 잘못 불러와서 생긴 듯.(이건 에러 중 하나)
- classname의 경로에 바로 넣어줬음(bg-[경로]) 또는 style = ({backgroundImage =url(경로))}이런 동적 import 방식에서
- 변경이 없는 파일은 import해서 넣어주는 정적 import 로 변경
- window 타입가드
- tailwind 사용자 지정값에 # 없는 사소한 오류 수정
- .next, node_modules 삭제하고 실행


