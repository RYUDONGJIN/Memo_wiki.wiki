## 서블릿 초기화 파라미터 : ServletConfig
* 특정 Servlet이 생성될 때 초기에 필요한 데이터들을 초기화 파라미터라고 한다.

* 사용 방법
1. web.xml에 기술하고 Servlet 파일에서 getInitParameter() 메소드를 이용해서 접근
2. Servlet 파일에 직접 기술 -> @WebInitParam에 초기화 파라미터 기술하고 ServletConfig 메소드 이용해서 불러오기

```
  <servlet>
  	<servlet-name>ServletInitParam</servlet-name>
  	<servlet-class>com.javalec.ex.ServletInitParam</servlet-class>
  	<init-param>
  		<param-name>id</param-name>
  		<param-value>abcde</param-value>
  	</init-param>
  	<init-param>
  		<param-name>pw</param-name>
  		<param-value>1234</param-value>
  	</init-param>
  	<init-param>
  		<param-name>path</param-name>
  		<param-value>C:\\CodeLab\\JSP\\projects\\hellojsp</param-value>
  	</init-param>
  </servlet>
  <servlet-mapping>
	<servlet-name>ServletInitParam</servlet-name>
	<url-pattern>/InitParam</url-pattern>  
  </servlet-mapping>
```
getInitParameter() 메소드를 이용해서 값을 불러온다 (상속받은 클래스의 메소드)
```
   String id = getInitParameter("id");
   String pw = getInitParameter("pw");
   String path = getInitParameter("path");
```
```
@WebServlet(urlPatterns = {"/ServletInitParamEx02"},
		initParams = {@WebInitParam(name="id", value="starwars"),
				@WebInitParam(name="pw", value="MaytheForcebeWithYou"),
				@WebInitParam(name="path", value="C:\\CodeLab\\workspace_jsp")
				
		})
```
