> 액션태그 중에서 Bean관련한 태그. 주로 데이터를 업데이트하고 얻어오는 역할
#### useBean
* 자바빈을 JSP 페이지에서 사용할 때 사용
```
<jsp:useBean id="student" class="com.javalec.ex.Student" scope="page"/>
```
#### setProperty
* 프로퍼티의 값을 세팅할 때 사용
```
<jsp:setProperty>
```
#### getProperty
* 프로퍼티의 값을 얻어낼 때 사용
```
<jsp:getProperty>
```
