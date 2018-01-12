## @RequestMapping
* URL을 컨트롤러의 메서드와 매핑할 때 사용하는 스프링 프레임워크의 어노테이션
* 클래스나 메소드 선언부에 @RequestMapping과 함께 URL을 명시하여 사용
* 메소드 레벨에서 정의한 @RequestMapping은 타입 레벨에서 정의되어 @RequestMapping의 옵션을 상속받음
* 메소드 내에서 viewName을 별도로 설정하지 않으면 @RequestMapping의 path로 설정한 URL이 그대로 viewName으로 설정

### options
#### path(혹은 value) : 요청된 URL에 따라 매핑
```
@RequestMapping(path = { "/addMovie.do", "/updateMovie.do" }) 
public String myMethod() {
    // "/addMovie.do", "/updateMovie.do" 두 URL 모두 처리한다.
}
```
> 속성명을 생략하고 @RequestMapping("/addMovie.do")와 같은 방식으로 사용할 수 있다.
#### method : GET, POST, PUT, DELETE 같은 HTTP Request method에 따라 매핑을 결정. 값은 enum 타입인 RequestMethod.
```
@RequestMapping(method = RequestMethod.POST)
public String myMethod() {
    // ...
}
```
#### params : 요청된 파라미터에 따라 매핑
```
@RequestMapping(params = {"param1=a", "param2", "!myParam"})
public String myMethod() {
    // ...
}
```
#### headers : 특정 헤더의 값에 따라 매핑. 와일드 카드 표현(*)도 지원
```
@RequestMapping(path = "/movie.do", headers = "content-type=text/*") 
public String myMethod() {
    // ...
}
```
> HTTP Request에 Content-Type 헤더 값이 "text/html", "text/plain" 모두 매칭이 된다.
#### produces TODO
```
@RequestMapping(path = "...", produces = "application/json")
@RequestBody
public HashMap<String, String> testMethod(Model model) {
    HashMap<String, String> map = new HashMap<String, String>();
    map.put("code", "0");
    return map;
}
```

