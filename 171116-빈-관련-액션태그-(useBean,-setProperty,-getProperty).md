> 액션태그 중에서 Bean관련한 태그. 주로 데이터를 업데이트하고 얻어오는 역할
#### useBean
* 자바빈을 JSP 페이지에서 사용할 때 사용
```
<jsp:useBean id="student" class="com.javalec.ex.Student" scope="page"/>
```
#### setProperty
* 프로퍼티의 값을 세팅할 때 사용
```
<jsp:setProperty name="student" property="name" value="홍길동"/>
```
#### getProperty
* 프로퍼티의 값을 가져올 때 사용
```
<jsp:getProperty name="student" property="name" />
```
#### Scope
* page : 생성된 페이지 내에서만 사용 가능.
* request : 요청된 페이지 내에서만 사용 가능.
* session : 웹브라우저의 생명주기와 동일하게 사용 가능.
* application : 웹 어플리케이션 생명주기와 동일하게 사용가능. 
