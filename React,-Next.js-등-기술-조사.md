# - SPA(Single-page application, 단일 페이지 애플리케이션)

**: 웹사이트에서 클릭과 같은 행동을 했을 때 전체 페이지가 로딩되는 대신, 현재 1개의 웹페이지에서 동적으로 데이터만 바뀌게 되는 것**

ex) 인스타, 페이스북 등에서 새로운 피드를 보기 위해 스크롤만 내리면 되는 것과 좋아요를 누를 때 페이지 전체가 로딩되지 않도록 하는 기능

→ 서버는 단지 JSON 파일만 보내주는 역할을 했고, html을 그리는 역할은 클라이언트 측에서 자바스크립트가 수행하게 되었다.

= **CSR(Client Side Rendering)**

**: 사용자가 웹 페이지에 들어왔을 때 브라우저가 자바스크립트 파일을 다운로드 받아 해석한 후 랜더링한다.**

→ 초기 페이지가 만들어질 때까지의 시간이 오래 걸린다는 단점

: 모양이 정해져 있기 때문에 모양에 관련된 모든 데이터들(좋아요 버튼 모양, 사진 사이즈, 글꼴 등)이 한 번에 먼저 내려와서 자리를 잡고,  
그 이후에 바뀌는 정보들이 넘어오게 되다 보니 처음 접속 시에는 속도가 느려질 수 밖에 없다.  
대신 그 이후에는 오히려 속도가 빨라진다.(빠른 인터랙션)

: 웹사이트에 모양이 많아지면 많아질수록 CSR을 사용하면 느려질 수밖에 없다.

+) 검색 엔진 최적화의 문제, 보안문제

→ 이러한 단점을 극복하기 위해 SSR을 사용하게 된다.

# - SSR(Server Side Rendering)

**: 사용자가 웹 페이지에 접속했을 때 서버가 사용자에게 랜더링될 HTML을 응답하여 브라우저가 바로 랜더링할 수 있게한다.**  
**그 후 CSR과 동일하게 자바스크립트 파일을 다운로드 받고 실행한다.**

: 기존에 사용하던 전통적인 웹사이트 방식

= 클릭할 때마다 서버에서 글 모양과 내용을 모두 한 번에 넘겨주는 것

→ 처음에는 먼저 모양이랑 데이터를 한 번에 넘겨서 화면을 만들어준 후에 다른 모양들을 점점 가져다주면 되지 않을까?

= 처음 화면도 빠르게 뜨고, 나중에는 모양은 이미 조금씩 가져갔으니 필요한 데이터만 넘겨주면 된다.


## SSR vs CSR 추가 정리  
### - SSR  
: 서버에서 렌더링을 작업하는 렌더링 방식.  
  전통적인 웹 어플리케이션 렌더링 방식으로 사용자가 웹 페이지에 접근할 때,  
  서버에 각각의 페이지에 대한 요청을 하며 서버에서 HTML 및 JavaScript 파일 등을 모두 다운로드해서 화면에 렌더링 하는 방식.  

😎 SSR은 초기 로딩 속도가 빠르고 SEO에 유리하다.  

😥 하지만, View를 변경할 때, 서버에 계속 요청해야 하므로 서버에 부담을 준다.  

### - CSR  
: 클라이언트 사이드 렌더링은 SPA로, 클라이언트 측에서 HTML을 반환한 후에,  
  JavaScript가 동작하면서 데이터만을 주고받아 클라이언트에서 렌더링을 진행하는 것.  

😎 초기 로딩 후, 서버에 재요청을 할 필요 없이 클라이언트 내에서 작업이 이뤄지므로 빠르다.

😥 하지만, 서버에서 View를 렌더링 하지 않고, 여러 자원(Resource)들을 다운을 받고 난 후 렌더링 하는 방식이기에   
초기 로딩 속도가 느리고, SEO에 대한 문제가 있다.


**-> SSR과 CSR을 적절히 활용해야 한다.**  
다양한 라이브러리를 통해 SSR과 CSR의 방식 모두 구성하는 방법이 존재한다.
  

# - React

: 웹사이트를 SPA로 만드는 것을 편하게 해주는 JavaScript 라이브러리다.

 → Component 기반으로 복잡한 UI 구성 가능

 → 클라이언트 쪽이 무거워지니, View만 관리하자는 철학으로 등장

# - Next.js

: React를 사용할 때, SSR을 매우 편하게 해주는 React 프레임워크다.

→ 코드 스플리팅, 간단한 클라이언트 사이드 라우팅 제공, 커스텀 API 서버, getInitialProps()

- 서버사이드 렌더링의 장점

    : 검색엔진 최적화

    : 초기 로딩 성능 개선

    : 그냥 검색엔진 최적화SEO (Search Engine Optimization)

    : 더욱 빠른 페이지 로드를 위한 코드 스플리팅 자동화

- [HMR](https://webpack.js.org/concepts/hot-module-replacement/)을 지원하는 웹팩 기반 환경
- Express나 Node.js와 같은 http 서버와 함께 구현 가능
- Babel, Webpack 설정 커스터마이징 가능

## ServerSide Cycle
1. Next Server가 GET 요청을 받는다.
2. 요청에 맞는 Page를 찾는다.
3. _app.js의 getInitialProps가 있다면 실행한다.
4. Page Component의 getInitialProps가 있다면 실행한다. pageProps들을 받아온다.
5. _document.js의 getInitialProps가 있다면 실행한다. pageProps들을 받아온다.
6. 모든 props들을 구성하고, _app.js > page Component 순서로 rendering.
7. 모든 Content를 구성하고 _document.js를 실행하여 html 형태로 출력한다.

# - Node.js

: 구글의 크롬 V8 자바스크립트 엔진을 기반으로한 비동기 IO 를 지원하는 고성능네트워크 서버다.

: 프로그래밍 언어로 Javascript를 사용한다.

: 2009년 유럽 JSConf의 라이언 달이 V8을 이용하여 자바스크립트의 강력함과 단순함을 활용한 이벤트 기반의 논블로킹 I/O를 주 컨셉으로 만든  
백엔드(Back-end) 자바스크립트기반 서버이다.

**→ Node.js 장점**

- 매우 빠른 고성능 서버비동기 처리로 인해 퍼포먼스가 증가한다.

- 한가지 언어(Javascript)를 사용하여 개발 할 수 있다. 서버-클라이언트 모두를 개발할 수 있다.

- 프론트엔드 개발자들이 직접 서버 개발을 할 수 있다. 즉, 프론트엔드 개발자는 하나의 어플리케이션을 혼자 개발 할 수 있다.

- 광범위한 커뮤니티이미 많은 커뮤니티들이 활성화 되어있다.

- 탁월한 생산성Java 언어를 사용하여 REST API + DB 기술을 사용하여 백엔드를 개발할 때와 node.js로 개발할 경우 node.js로 개발할때 더 빠르게 개발 할 수 있다.  
(단, 프로젝트의 시나리오에 따라 달라질 수 있다.)

**→ Node.js 사용 시 주의사항**

- 싱글스레드이기 때문에 하나의 작업 자체가 시간이 많이 걸리면 전체 시스템의 성능이 낮아진다. CPU를 많이 사용하지 않는 작업 위주로 개발되어야 한다.

- 코드의 가독성이 좋지않다. 자바에 비해 자바스크립트는 코드의 가독성이 좋지 않기 때문이다. 코드의 가독성이 좋지 않다보니, 유지보수가 어려워 질 수 있다.

- 실행해봐야 에러를 확인 할 수 있다. 컴파일시 확인이 불가하다.

- 프로그래밍 컨셉이 기존의 서버사이드 컨셉과는 달라서 적응 시간이 필요하다.  
  코드를 순차적으로 실행하는 것이 아니라, 비동기 방식으로 이벤트를 보내 놓고, 그 응답에 대한 이벤트가 오면 핸들러를 통해서 처리하는 형식이기 때문에,  
기존 서버 프로그래밍 모델과는 많은 차이가 있다.

**→ Node.js를 사용하는데 적합한 어플리케이션은?**

- Node.js 의 특징을 살펴보면 짧은 시간에 대량의 클라이언트 요청을 처리하는 웹 어플리케이션을 개발하기엔 적합하나,  
CPU의 사용이 높게 필요한 어플리케이션의 경우(특히, 하나의 작업처리 시간이 길게 필요한 경우)에는 오히려 성능이 좋지 않을 수 있을 것 같다.  

- 간단히 말하면, Node.js는 간단하지만 많은 양의 처리를 요하는 서버를 구축할 때 효율이 좋다.

# - Express

:  Express.js는 Node.js를 위한 빠르고 간편한 웹 프레임워크다.

"Express.js는 Node.js의 핵심 모듈인 **http**와 [Connect](http://www.senchalabs.org/connect/) 컴포넌트를 기반으로 하는 웹 프레임워크다.  
그러한 컴포넌트를 미들웨어(middleware)라고 하며, 설정보다는 관례(convention over configuration)와 같은 프레임워크의 철학을 지탱하는 주춧돌에 해당한다.  
즉, 개발자들은 특정 프로젝트에 필요한 라이브러리를 어떤 것이든 자유롭게 선택할 수 있으며, 이는 개발자들에게 유연함과 수준 높은 맞춤식 구성을 보장한다."

(쉽게 말하면, Node.js 개발시 개발을 빠르고 손쉽게 할 수 있도록 도와주는 역할을 한다. 이것은, 미들웨어(Middleware) 구조때문에 가능한 것이다.  
자바스크립트코드로 작성된 다양한 기능의 미들웨어는 개발자가 필요한 것만 선택하여 익스프레스와 결합해 사용할 수 있다.)

# - next js의 배포 방식 → vercel

: [vercel](https://vercel.com/) 이란 회사는 다양한 플랫폼을 https 보안형태로 배포해준다.  
build 부터 수동 배포를 도와주는데 몇가지 제약이 있긴하지만 간단한 프로젝트 배포에는 이만한 것이 없다고 생각한다.

: 가입을 하고 메인 페이지를 가면 NewProject에서 자신의 github페이지를 연결해서 배포하고 싶은 레포지토리를 연결하면  
master 브렌치 기준 (바꿀수도 있다) 으로 빌드하여 배포해준다. 이때 배포는 production형태가 아니지만 충분하다. (production 배포도 가능하다)

### - 참고 사이트

[SPA, SSR (왜 Next.js를 사용하는가?)](https://velog.io/@jereint20/SPA-SSR-%EC%99%9C-Next.js%EB%A5%BC-%EC%82%AC%EC%9A%A9%ED%95%98%EB%8A%94%EA%B0%80)

[SSR(Sever Side Rendering)과 CSR(Client Side Rendering)](https://ivorycode.tistory.com/entry/SSRSever-Side-Rendering%EA%B3%BC-CSRClient-Side-Rendering)

[Next.js 제대로 알고 쓰자](https://medium.com/@msj9121/next-js-%EC%A0%9C%EB%8C%80%EB%A1%9C-%EC%95%8C%EA%B3%A0-%EC%93%B0%EC%9E%90-8727f76614c9)

[서버 사이드 렌더링 그리고 클라이언트 사이드 렌더링](https://asfirstalways.tistory.com/244)

[서버사이드 렌더링 (개발자라면 상식으로 알고 있어야 하는 개념 정리 ⭐️)](https://www.youtube.com/watch?v=iZ9csAfU5Os)

[Next.js 필요한 것만 빨리 배우기](https://velog.io/@jakeseo_me/Next.js-%EB%B9%A8%EB%A6%AC-%EB%B0%B0%EC%9A%B0%EA%B8%B0-y0jz9oebn0)

[SSR 개념 이해와 Next.js로 실습까지 해보는 SSR 환경 구축하기](https://velog.io/@jeff0720/Next.js-%EA%B0%9C%EB%85%90-%EC%9D%B4%ED%95%B4-%EB%B6%80%ED%84%B0-%EC%8B%A4%EC%8A%B5%EA%B9%8C%EC%A7%80-%ED%95%B4%EB%B3%B4%EB%8A%94-SSR-%ED%99%98%EA%B2%BD-%EA%B5%AC%EC%B6%95)

[Next js 구동방식과 getInitialProps](https://velog.io/@cyranocoding/Next-js-%EA%B5%AC%EB%8F%99%EB%B0%A9%EC%8B%9D-%EA%B3%BC-getInitialProps)

[Node.js, Express 개념정리하기](https://ithub.tistory.com/32)

[Next js - [Vercel 로 배포하기] 📦](https://velog.io/@doodream/Next-js-%EB%B0%B0%ED%8F%AC%ED%95%98%EA%B8%B0)