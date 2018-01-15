## 숫자 처리 함수
* ABS : 절대값
* FLOOR : 소수점 아래를 잘라냄
* POWER(m, n) : m의 n승을 반환
* SIGN : SIGN(n)  n<0 이면 -1, n=0이면 0, n>0이면 1을 반환
* ROUND : 특정 자리수에서 반올림
* TRUNC : 특정 자리수에서 잘라냄
* MOD : 입력 받은 수를 나눈 나머지 값을 반환
> SELECT empno,ename FROM emp WHERE MOD(empno, 2)=1;
***
## 문자 처리 함수
* LOWER : 소문자로 변환
> SELECT UPPER('welcome') FROM dual;
* UPPER : 대문자로 변환
* INITCAP : 첫 글자만 대문자로 나머지 글자는 소문자로 변환
* CONCAT : 문자의 값을 연결
* SUBSTR : 문자를 잘라 추출
* SUBSTRB : 문자를 잘라 추출
* LENGTH : 문자의 길이를 반환
* LENGTHB : 문자의 길이를 반환
* LPAD, RPAD : 입력 받은 문자열과 기호를 정렬하여 특정 길이의 문자열로 반환
* TRIM : 잘라내고 남은 문자를 표시
* CONVERT : CHAR SET 을 변환
* CHR : ASCII 코드 값으로 변환
* ASCII : ASCII 코드 값을 문자로 변환
* REPLACE : 문자열에서 특정 문자를 변경