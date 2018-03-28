## AOP(Aspect Oriented Programing) 
* 상속을 통한 방법에 한계가 있어서 등장, 핵심기능과 공통 기능을 분리 시켜놓고, 공통 기능을 필요로 하는 핵심 기능들에서 사용하는 방식
* 공통 기능을 핵심 기능과 분리해놓고, 공통 기능 중에서 핵심 기능에 적용하고자 하는 부분에 적용하는 것
* 트랜잭션, 로깅, 보안과 같은 엔터프라이즈 서비스를 적용하고 깔끔한 코드를 유지
* Aspect : 공통 기능
* Advice : Aspect의 기능 자체
* Joinpoint : Advice를 적용해야 되는 부분(ex.필드, 메소드) 
* Pointcut : Joinpoint의 부분으로 실제로 Advice가 적용된 부분
* Weaving : Advice를 핵심 기능에 적용하는 행위
### Advice 종류
* <aop:around> : 메소드 실행 전/후 및 exception 발생시 advice 실행
* <aop:before> : 메소드 실행 전에 advice 실행
* <aop:after-returning> : 정상적으로 메소드 실행 후에 advice 실행
* <aop:after-throwing> : 메소드 실행 중 exception 발생시 advice 실행
* <aop:after> : 메소드 실행 중 exception이 발생하여도 advice 실행
### @Aspect를 이용한 AOP구현
* 의존 설정(pom.xml)
* @Aspect 어노테이션을 이용한 Aspect클래스 제작
* XML파일에 <aop:aspectj-autoproxy/> 설정
### AspectJ Pointcut 표현식
* @Pointcut("execution(public void get*(..))") 
* @Pointcut("within(com.javalec.ex.*)")
* @Pointcut("bean(student)")
### Student.java
```
package com.javalec.ex;

public class Student {

	private String name;
	private int age;
	private int gradeNum;
	private int classNum;
	
	public String getName() {
		return name;
	}
	public void setName(String name) {
		this.name = name;
	}
	public int getAge() {
		return age;
	}
	public void setAge(int age) {
		this.age = age;
	}
	public int getGradeNum() {
		return gradeNum;
	}
	public void setGradeNum(int gradeNum) {
		this.gradeNum = gradeNum;
	}
	public int getClassNum() {
		return classNum;
	}
	public void setClassNum(int classNum) {
		this.classNum = classNum;
	}
	
	public void getStudentInfo() {
		System.out.println("이름 : " + getName());
		System.out.println("나이 : " + getAge());
		System.out.println("학년 : " + getGradeNum());
		System.out.println("반 : " + getClassNum());
	}	
}
```
### LogAop.java
```
package com.javalec.ex;

import org.aspectj.lang.ProceedingJoinPoint;
import org.aspectj.lang.annotation.Around;
import org.aspectj.lang.annotation.Aspect;
import org.aspectj.lang.annotation.Before;
import org.aspectj.lang.annotation.Pointcut;

@Aspect
public class LogAop {
	
	@Pointcut("within(com.javalec.ex.*)")
	private void pointcutMethod() {
	}
	
	@Around("pointcutMethod()")
	public Object loggerAop(ProceedingJoinPoint joinpoint) throws Throwable {
		String signatureStr = joinpoint.getSignature().toShortString();
		System.out.println(signatureStr + "is start");
		long st = System.currentTimeMillis();
		
		try {
			Object obj = joinpoint.proceed();
			return obj;
		} finally {
			long et = System.currentTimeMillis();
			System.out.println(signatureStr + "is finished");
			System.out.println(signatureStr + "경과시간" + (et-st));
		}
	}
	
	@Before("within(com.javalec.ex.*)")
	public void beforeAdvice() {
		System.out.println("before");
	}
}
```
### applicationCTX.xml
```
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xmlns:aop="http://www.springframework.org/schema/aop"
	xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd
		http://www.springframework.org/schema/aop http://www.springframework.org/schema/aop/spring-aop-3.2.xsd">
	
	<aop:aspectj-autoproxy/>
	<bean id="logAop" class="com.javalec.ex.LogAop"/>
	
	<bean id="student" class="com.javalec.ex.Student">
		<property name="name" value="홍길동"/>
		<property name="age" value="10" />
		<property name="gradeNum" value="3"/>
		<property name="classNum" value="5"/>
	</bean>

</beans>
```
### MainClass.java
```
package com.javalec.ex;

import org.springframework.context.support.AbstractApplicationContext;
import org.springframework.context.support.GenericXmlApplicationContext;

public class MainClass {
	
	public static void main(String[] args) {
		
		AbstractApplicationContext ctx = new GenericXmlApplicationContext("classpath:applicationCTX.xml");
		
		Student student = ctx.getBean("student", Student.class);
		student.getStudentInfo();
		
		ctx.close();
	}
}
```