저희 프로젝트는 로그인 기능이  
UI (컴포즈 스크린, feature.auth 모듈)  
->  ViewModel (feature.auth 모듈)  
->  로그인 유스케이스(core.domain 모듈)  
->  레포지토리(core.data 모듈)  
->  구글 데이터소스(core.data 모듈) 로 이어 지도록 만들었습니다.

그리고 구글 로그인을 하기 위해선 CredentialManager에 context를 넣어야 했습니다.
저는 이걸 힐트의 @ApplicationContext 를 주입 받아서 해결했습니다.

그러고 팀원들에게 보여주고 각자 이 코드를 실행을 하는데 몇명은 오류가 났었습니다.
문제를 알아보니 안드로이드의 옛날 버전은 힐트의 @ApplicationContext를 주입 받은 context를 CredentialManager에 넣으면 문제가 있다고 합니다.

이 문제를 해결하기 위해서 UI부터 구글 데이터 소스까지 쭉 context를 주입해야 했습니다. 이러면 문제는 해결하지만 계속 주입받는게 좋은 그림같지가 않았습니다.

그래서 결국 feature.auth 모듈에 sns라는 폴더를 만들고 구글에서 인텐트를 사용하는 CredentialManager를 받도록 했습니다.
