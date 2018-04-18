## servlet-context.xml myBatis 설정
```
<beans:bean name="dataSource" class="org.springframework.jdbc.datasource.DriverManagerDataSource">
   <beans:property name="driverClassName" value="oracle.jdbc.driver.OracleDriver"/>
   <beans:property name="url" value="jdbc:oracle:thin@localhost:1521:xe" />
   <beans:property name="username" value="scott" />
   <beans:property name="password" value="tiger" />
</beans:bean>

<beans:bean name="template" class="org.springframework.jdbc.core.JdbcTemplate">
   <beans:property name="dataSource" ref="dataSource" />
</beans:bean>

<beans:bean name="dao" class="com.javalec.spring.mybatis.dao.ContentDao">
   <beans:property name="template" ref="template" />
</beans:bean>


```