# 📃 회원가입 페이지

 ### 공통 기능 1. 슬라이드 배너

>  서비스 예시

| web |
|-----|
|<img src="https://user-images.githubusercontent.com/73993670/203254886-385d7bc0-edce-40d1-8d87-acba5733db58.gif"/> |

>  기능 설명
- 라이브러리 없이 position 속성과 useEffect interval: NodeJS.Timeout; 을 사용하여 페이지 전환 화면 구현
- nav 버튼 클릭 시 해당 배너 위치 이동 구현
- onMouseEnter일 경우 페이지 전환 없는 예외 처리 handleMouseLeave 일 경우에만 페이지 전환 구현


### 페이지별 기능 1.  유효성 검사 (회원가입)

>  서비스 예시

| web |
|-----| 
|<img src="https://user-images.githubusercontent.com/73993670/203254375-f6c84bba-0f34-4376-84f9-5bc0bb9ada59.gif"/> |

>  기능 설명
- 아이디, 비밀번호, 전화번호 실시간 유효성 검사 코드 구현
- react의 useReducer를 사용하여 조건별 예외(에러) 처리 코드 구현
- form tag의 onSubmit 와 disabled 버튼을 활용하여 버튼 활성 시 api 요청 처리 구현
- onKeyUp 을 사용하여 엔터 엔터 시 데이터 요청 처리