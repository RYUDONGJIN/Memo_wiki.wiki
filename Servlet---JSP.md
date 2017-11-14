## Servlet

* 동적 웹어플리케이션 컴포넌트
* .java 확장자
* 클라이언트의 요청에 동적으로 작동하고, 응답은 html을 이용.
* java thread 이용하여 동작
* MVC패턴에서 Controller로 이용.


***
```
1. web.xml을 이용한 매핑
<servlet-name> : 임의의 이름을 만들어준다
<sevlet-class> : 매핑할 클래스 파일명을 패키지명을 포함하여 정확하게 입력한다.
<url-pattern> : servlet-class의 클래스를 매피할 임의의 이름을 입력한다. '/'로 시작해야한다.

2. 어노테이션을 이용한 매핑 
@WebServlet("/")
```