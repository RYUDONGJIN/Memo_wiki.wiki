## JSP PageDirective

* language : JSP 스크립트 코드에서 사용되는 프로그래밍 언어를 지정
* contentType : JSP가 생성할 문서의 타입을 지정
* import : JSP 페이지에서 사용할 자바 클래스를 지정한다.
* session : JSP 페이지가 세션을 사용할지의 여부를 지정한다. true/false
* buffer : JSP페이지의 출력 버퍼크기를 지정. 최소 8kb
* autoFlush : 출력버퍼가 다 찼을 경우 자동으로 버퍼에 있는 데이터를 출력스트림에 보내고 비울지의 여부를 나타냄
* info : JSP 페이지에 대한 설명을 입력
* pageEncoding : JSP 페이지 자체의 캐릭터 인코딩을 지정.
* errorPage : JSP 페이지를 실행하는 도중 에러가 발생할 때 보여줄 페이지를 지정
* isErrorPage : 현재 페이지가 에러가 발생될 때 보여지는 페이지인지의 여부를 지정. true/false
***
#### 주요 에러 응답 상태 코드
* 200 : 요청이 정상적으로 처리 됨
* 307 : 임시로 페이지가 리다이렉트 됨
* 400 : 클라이언트의 요청이 잘못된 구문으로 구성 됨
* 401 : 접근이 허용되지 않음
* 404 : 지정된 URL 을 처리하기 위한 자원이 존재하지 않음
* 405 : 요청된 메서드는 허용되지 않음
* 500 : 서버 내부 에러 (JSP에서 익셉션이 발생하는 경우)
* 503 : 서버가 일시적으로 서비스를 제공할 수 없음 (급격하게 부하가 몰리거나 서버가 임시 보수 중인 경우)
***
#### web.xml 파일 에러 페이지 지정
* \<error-page\> 태그는 하나의 에러페이지를 지정한다.
* \<error-code\> 태그는 에러상태 코드를 지정한다. 에러 코드별로 지정한다.
* \<exception-type\> 태그는 익셉션을 지정한다. 익셉션별로 지정한다.
* \<location\> 태그는 에러 페이지의 위치를 지정한다.
```
<!-- web.xml --> 
<error-page> 
	<error-code>404</error-code> 
	<location>/error404.jsp</location> 
</error-page> 
<error-page> 
	<error-code>404</error-code> 
	<location>/error500.jsp</location> 
</error-page> 
<error-page> 
	<exception-type>java.lang.NullPionterException</exception-type> 
	<location>/errorNull.jsp</location> 
</error-page>

```