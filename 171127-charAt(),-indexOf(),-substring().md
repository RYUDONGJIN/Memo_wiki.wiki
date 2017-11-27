1. charAt(인수)
* 인수번째의 문자를 읽어낸다.
> "abcde".charAt(2): 'c'. 0부터 시작하기 때문에 3번째 'c'가 읽어진다.
* 문자열에 숫자로 인덱스를 지정하면 문자가 나옵니다.
> String str = "abcd"; System.out.println(str.charAt(1)); 결과값 'b'. <br>

2. indexOf(문자)
* 해당 문자가 들어있는 위치를 알려 줍니다.(문자가 없으면 -1 반환)
> "abcde".indexOf("e")에는 4. 0부터 시작하기 때문. "(lastIndexOf는 뒤에서부터 셈)" <br>
 
3. substring(인수, 인수)
* 문자열을 읽어낸다.
* 첫번째 인수는 시작지점 문자(반환값에 포함),
* 두번째 인수는 끝지점의 다음 문자(반환값에 포함하지 않는다.)
> "abcde".substring(1, 3)은 "bc". 0부터 시작하기 때문. <br>
> "abcde".substring(1)은 "bcde".