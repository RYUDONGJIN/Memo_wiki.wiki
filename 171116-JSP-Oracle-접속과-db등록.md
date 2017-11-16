```
<%@page import="java.sql.PreparedStatement"%>
<%@page import="java.sql.DriverManager"%>
<%@page import="java.sql.Connection"%>
<%@ page language="java" contentType="text/html; charset=UTF-8"
    pageEncoding="UTF-8"%>
<!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN" "http://www.w3.org/TR/html4/loose.dtd">
<html>
<head>
<meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
<title>Insert title here</title>
</head>
<body>
<%
	request.setCharacterEncoding("UTF-8"); //한글 처리
	//취미 부분은 별도로 읽어드려서 다시 빈클레스에 저장
	String[] hobby = request.getParameterValues("hobby");
	//배열에 있는 내용을 하나의 스트링으로 저장
	String textHobby = "";
	
	for(int i=0; i< hobby.length; i++){
		textHobby += hobby[i]+" ";
	}
%>
	<!-- useBean을 이용하여 한꺼번에 데이터를 받아옴 -->
	<jsp:useBean id="mbean" class="model.MemberBean">
		<jsp:setProperty name="mbean" property="*" /><!-- 전체를 맵핑시킨다 -->
	</jsp:useBean>
<%
	//기존 취미는 주소번지가 저장되기 때문에 위 배열의 내용을 하나의 String으로 저장한 변수를 다시 입력
	mbean.setHobby(textHobby); 
	//오라클에 접속하는 소스를 작성(그전에 톰캣 lib에 ojdbc6.jar파일 넣기)
	String id = "system";//접속id
	String pw = "123456";//접속pw
	String url = "jdbc:oracle:thin:@localhost:1522:XE";//접속url
	try{
		//1. 해당 데이터베이스를 사용한다고 선언(클래스를 등록 == 오라클용을 사용)
		Class.forName("oracle.jdbc.driver.OracleDriver");
		//2. 해당 데이터베이스에 접속
		Connection con = DriverManager.getConnection(url, id, pw);
		//3. 접속 후 쿼리준비하여
		String sql = "INSERT INTO MEMBER VALUES(?,?,?,?,?,?,?,?)";
		//4. 쿼리를 사용하도록 설정
		PreparedStatement pstmt = con.prepareStatement(sql);
		//PreparedStatement: JSP에서 쿼리를 사용하도록 설정하는 클래스
		//5. ?에 맞게 데이터를 맵핑
		pstmt.setString(1, mbean.getId());
		pstmt.setString(2, mbean.getPw1());
		pstmt.setString(3, mbean.getEmail());
		pstmt.setString(4, mbean.getTel());
		pstmt.setString(5, mbean.getHobby());
		pstmt.setString(6, mbean.getJob());
		pstmt.setString(7, mbean.getAge());
		pstmt.setString(8, mbean.getInfo());
		//6. 오라클에서 쿼리를 실행하시오
		pstmt.executeUpdate();//insert, update, delete 시 사용하는 메소드
		//7. 자원 반납
		con.close();
	}catch(Exception e){
		e.printStackTrace();
	}
%>
 	오라클 접속 완료 / 데이터 입력 완료
</body>
</html>
```