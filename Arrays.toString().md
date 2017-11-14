## Arrays.toString()

* Arrays.toString(Object[] a) 메서드는 지정된 개체 배열의 캐릭터 라인 표현을 돌려준다. 
* 배열에 요소 이외의 배열이 포함되어있는 경우, 그들은에 의해 문자열로 변환.

```
String[] majors = {"수학", "영어", "과학", "한국사"};
Arrays.toString(major);

출력결과: [수학, 영어, 과학, 한국사]
```