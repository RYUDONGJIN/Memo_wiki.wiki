### 커넥션풀(DBCP) 사용이유
* JDBC를 통하여 DB에 연결하기 위해서는 드라이버(Driver)를 로드하고 커넥션(connection) 객체를 받아와야 한다.
* JDBC를 사용하면 사용자가 요청을 할 때마다 매번 드라이버를 로드하고 커넥션 객체를 생성하여 연결하고 종료해서 비효율적
* 이런 문제 해결을 위해 커넥션풀(DBCP)사용
### 커넥션풀(DBCP)
* 웹 컨테이너가 실행되면서 커넥션(connection)객체를 미리 풀(pool)에 생성
* DB와 연결된 커넥션을 미리 생성해서 pool 속에 저장해 두고 있다가 필요할 때 가져다 쓰고 반환
* 데이터베이스의 부하를 줄이고 유동적으로 연결을 관리
> server.xml 내용 수정
```
<Context docBase="DataBase" path="/DataBase" reloadable="true" source="org.eclipse.jst.jee.server:DataBase" >
	<Resource name="jdbc/pool" auth="Container" type="javax.sql.DataSource" 
		driverClassName="oracle.jdbc.driver.OracleDriver" loginTimeout="10" maxWait="5000"
		username="system" password="123456" url="jdbc:oracle:thin:@localhost:1522:XE" />
</Context>
```
> 커넥션 메소드 생성
```
        Connection con;//데이터베이스에 접근할 수 있도록 설정
	PreparedStatement pstmt; //데이터베이스에서 쿼리를 실행시켜주는 객체
	ResultSet rs; //데이터베이스의 테이블의 결과를 리턴받아 자바에 저장해주는 객체	
	
	//데이터베이스에 접근할 수 있도록 도와주는 메소드
	public void getCon() {
		//커넥션풀을 이용하여 데이터베이스에 접근
		try {
			//외부에서 데이터를 읽어드려야 하기에
			Context initctx = new InitialContext();
			//톰캣 서버에 정보를 담아놓은 곳으로 이동
			Context envctx = (Context) initctx.lookup("java:comp/env");
			//데이터 소스 객체를 선언
			DataSource ds = (DataSource) envctx.lookup("jdbc/pool");
			//데이터 소스를 기준으로 커넥션을 연결해주시오
			con = ds.getConnection();
		} catch (Exception e) {
			e.printStackTrace();
		}
	}
```