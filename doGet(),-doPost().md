## doGet()

* 보안에 취약
* Get방식 요청 한글처리 \<server.xml\> 수정
> \<Connector URIEncoding="UTF-8"\>

```
protected void doGet(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
		System.out.println("doGet");
		
		response.setContentType("text/html; charset=UTF-8");
		PrintWriter writer = response.getWriter();
		writer.println("<html>");
		writer.println("<head>");
		writer.println("</head>");
		writer.println("<body>");
		writer.println("HelloWorld!");
		writer.println("</body>");
		writer.println("</html>");
		
		writer.close();
	}
```

## doPost()

* 보안에 강점
* form태크의 전달방식(method)이 post일 때 동작한다.
* Post방식 요청 한글처리 
> request.setCharacterEncoding() 메소드 이용


```
protected void doPost(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
		System.out.println("doPost");
		
		response.setContentType("text/html; charset=UTF-8");
		PrintWriter writer = response.getWriter();
		
		writer.println("<html>");
		writer.println("<head>");
		writer.println("</head>");
		writer.println("<body>");
		writer.println("<h1>POST방식입니다. doPost() 호출</h1>");
		writer.println("</body>");
		writer.println("</html>");
		
		writer.close();
	}
```