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

```
<?xml version="1.0" encoding="UTF-8"?>
<web-app xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns="http://xmlns.jcp.org/xml/ns/javaee" xsi:schemaLocation="http://xmlns.jcp.org/xml/ns/javaee http://xmlns.jcp.org/xml/ns/javaee/web-app_3_1.xsd" id="WebApp_ID" version="3.1">
  <display-name>hellojsp</display-name>
  <welcome-file-list>
    <welcome-file>index.html</welcome-file>
    <welcome-file>index.htm</welcome-file>
    <welcome-file>index.jsp</welcome-file>
    <welcome-file>default.html</welcome-file>
    <welcome-file>default.htm</welcome-file>
    <welcome-file>default.jsp</welcome-file>
  </welcome-file-list>
  
  <servlet>
  	<servlet-name>helloworld</servlet-name>
  	<servlet-class>com.javalec.ex.HelloWorld</servlet-class>
  </servlet>
  <servlet-mapping>
  	<servlet-name>helloworld</servlet-name>
  	<url-pattern>/hw</url-pattern>
  </servlet-mapping>
</web-app>
```
***
#### Servlet 라이프사이클(생명주기)
* Servlet은 최초 요청시 객체가 만들어져 메모리에 로딩되고 이후 요청시에는 기존의 객체를 재활용.

1. Servlet 객체 생성 (최초 한번)
* ` 선처리 : @PostConstruct [init()실행 전]`
2. Init() 호출 (최초 한번)
3. service(), doGet(), doPost() 호출 (요청시 매번)
4. destroy() 호출 (마지막 한번_servlet 수정, 서버 재가동 등등)
* ` 후처리 : @PreDestroy [destroy()실행 후]`

***

![](http://cfile6.uf.tistory.com/image/1977A80F4C2B3E31626E40)