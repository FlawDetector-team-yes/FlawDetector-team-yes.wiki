<details>
 <summary>
  <h2>
   08/19
  </h2>
 </summary>

### KEEP (유지)
**좋았던 점**, **배운 점, 성공적으로 수행한 것**, **긍정적인 경험**을 기록해요.
- 크롤링..? 
- 크롤링이란 웹 내에서 필요한 데이터를 추출.
- 프로젝트에 맞는 크롤링 사용하기 selenium


### Problem (문제)
프로젝트 동안 발생한 **문제나 어려움**, **부족했던 점**을 기록해요.

- 동적 크롤링을 하기 위해서는 selenium을 이용해야한다. 하지만 python언어이기떄문에 우리 프로젝트에 입히기가 고민이다.

### Try (시도)

-동적 크롤링 알아보기.
 
</details>

<details>
 <summary>
  <h2>
   08/20
  </h2>
 </summary>

### KEEP (유지)
**좋았던 점**, **배운 점, 성공적으로 수행한 것**, **긍정적인 경험**을 기록해요.

- 동적 크롤링을 알아보던 중 puppeteer에 대해 알게되었다. puppeteer는 javascript언어 node환경에서만 이루어진다.
- 우리 프로젝트에 나중에 유지보수성이나 호환성등을 고려해봤을때 selenium보다는 puppeteer가 맞다고 생각한다.


### Problem (문제)
프로젝트 동안 발생한 **문제나 어려움**, **부족했던 점**을 기록해요.

- puppeteer는 지원 브라우저가 크롬만 지원한다고한다. 그렇다면 다른브라우저에서는..

### Try (시도)

-none
 
</details>

<details>
 <summary>
  <h2>
   08/21
  </h2>
 </summary>

### KEEP (유지)
**좋았던 점**, **배운 점, 성공적으로 수행한 것**, **긍정적인 경험**을 기록해요.

- 오프라인회의 시간을 통해 팀원분들이랑 gitOAuth 및 firebase에 대해 설정하였다.
- 사전 지식이 없던 나에게는 팀원분들 덕분에 큰 도움이 되었다. 앞으로 프로젝트하는데 있어 필요하기 떄문에 알아보고 더 노력해야겠다.


### Problem (문제)
프로젝트 동안 발생한 **문제나 어려움**, **부족했던 점**을 기록해요.

- gitOAuth, firebase에 대한 지식부족. 
- firebase는 nosql이기때문에 관계형데이터베이스가 아니다.하지만 데이터를 불러오는 과정에서 query가능.-
- gitOAuth session유지..?  

### Try (시도)

- none
</details>

<details>
 <summary>
  <h2>
   08/22
  </h2>
 </summary>

### KEEP (유지)
**좋았던 점**, **배운 점, 성공적으로 수행한 것**, **긍정적인 경험**을 기록해요.

- gitOAuth을 통해 로그인이 성공한 정보가 session에 있다. 그 정보를 전역으로 관리하기 위해 전역에 담기 성공.


### Problem (문제)
프로젝트 동안 발생한 **문제나 어려움**, **부족했던 점**을 기록해요.

- 전역으로 관리하기 위해서는 zustand를 사용해 관리하기로 하였는데 그렇다면 serverCompononet는 어떻게 관리해야할까..

### Try (시도)

- none
</details>

<details>
 <summary>
  <h2>
   08/23
  </h2>
 </summary>

### KEEP (유지)
**좋았던 점**, **배운 점, 성공적으로 수행한 것**, **긍정적인 경험**을 기록해요.

- nextauth를 사용하여 server, client component에 적용.
  - server 컴포넌트는 getSession을 통해 session에 있는 데이터를 가져 올 수 있다.
  - client 컴포넌트는 server 컴포넌트에서 SessionProvider로 감싸서 useSession을 통해 가져 올 수 있다.


### Problem (문제)
프로젝트 동안 발생한 **문제나 어려움**, **부족했던 점**을 기록해요.

- 전역으로 관리하기 위해서 Server Client 컴포넌트에서 session값을 가져오는데 고민하고있었다. 하지만 혼자 해결하지못해 팀원
  분들과 고민한결과 nextAuth에 대해 알아보게 되었고 같이 고민한 결과 성공적으로 전역으로 관리할 수 있게 되었다.

### Try (시도)

- puppeteer을 통해 cnnvd데이터 동적크롤링하기.

</details>
