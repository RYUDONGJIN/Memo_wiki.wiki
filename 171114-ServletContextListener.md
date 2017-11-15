## ServletContextListener

* 웹어플리케이션의 생명주기를 감시하는 리스터.
* 리스너의 해당 메소드가 웹 어플리케이션의 시작과 종료시 호출
* contextInitialized() , contextDestroyed()

#### 실행 순서
> contextInitialized() -> @PostConstruct -> init() -> doGet()/doPost()/service() -> destroy() -> @PreDestroy -> contextDestroyed() 
```
  <listener>
  	<listener-class>com.javalec.ex.ContextListenerEx</listener-class>
  </listener>
```

```
@WebListener
public class ContextListenerEx implements ServletContextListener{
	public ContextListenerEx() {
	}
	@Override
	public void contextDestroyed(ServletContextEvent arg0) {
		System.out.println("contextDestroyed");
	}
	@Override
	public void contextInitialized(ServletContextEvent arg0) {
		System.out.println("contextInitialized");
	}
}
```