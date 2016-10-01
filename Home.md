회원가입과 로그인을 하는 기초적인 MVC 예입니다.
Model-필요한 기초 변수들의 정의
View-웹상(브라우저)로 보이는 시각적인 요소
Controller-데이터와 BL(business Logic) 간의 상호동작 을 기준으로 코드를 나누게 됩니다.
보통 Model - java 프로젝트, View - jsp, Contoller - Servlet으로 구성됩니다.
또한 service라는 폴더에는 프로그램 구동에 필요한 메소드들을 정의해 놓습니다.

보통 회원가입같은 프로그램은 DB를 사용하지만 가볍게 예제를 하기 위해서 DB가 아닌 해쉬맵을 사용하였습니다.
해쉬맵을 모르시는 분들을 위해 간단히 설명하자면
service-CustomerService에서 해쉬맵을 정의하였고 아래에 addCustomer라는 메소드의 map(여기선 customers).put으로
해쉬맵에 저장을 시키게됩니다.
또한 사이트가 넘어가게 되면서 속성의 값들을 전해줘야하기에 setAttribute를 사용했고 dispatcher로 request를 유지하며 다른 웹 리소스로 위임시켜줍니다.

나머지는 코드를 천천히 보시면 이해가는 부분이니 생략하겠습니다