
## 반복문
특정 구문을 여러번 반복해서 실행할 때 사용하는 자바스크립트 제어문

자바스크립트에서 제공하는 반복문 종류
- __for__ : 일반적으로 사용하는 방법, 반복 횟수가 정해진 경우 주로 사용
- __while__ : 간결하게 처리할 수 있는 반복문, 무한 반복하는 경우 주로 사용
  
**for와 while 차이점**  
for문 사용 분야  
+ 반복 횟수가 정해진 경우
+ 배열과 함께 주로 많이 사용

while문 사용분야  
+ 무한루프나 특정 조건에 만족할 때까지 반복해야 하는 경우
+ 주로 파일 읽고 쓰기에 많이 사용

[참고 코드](https://jsbin.com/cetapujuca/edit?html,js,console,output)  
[문제](http://www.geeksforgeeks.org/changeadd-only-one-character-and-print-exactly-20-times/)


## 함수
특정 기능을 하는 구문을 독립된 부품으로 만들어 재사용하고자 할 때 사용하는 문법

**함수 관련 내용**
+ 매개변수(파라미터 또는 인수)
+ 지역변수 전역변수
+ 리턴값
+ 함수 호출
+ 함수 정의
+ 함수 리터럴
+ 함수 이름 규칙

**함수 만들기**
+ function 키워드 사용
+ 함수 이름
+ {} 함수 영역
+ 함수이름() 으로 함수 호출
```js
function 함수 이름 {
	여러개의 변수+연산자+형변환+조건문+반복문을 활용해 만들어진 특정 기능을 하는 구문
}
```
> **냄새 나는 코드(Code smell)**
> 문제를 일으킬 가능성이 있는 프로그램 소스 코드의 증상을 가리키능 용어
> Kent Back의 책 Refactoring 에서 사용됨. [참조](https://ko.wikipedia.org/wiki/%EC%BD%94%EB%93%9C_%EC%8A%A4%EB%A9%9C)  
> [리팩토링 책에서 정의한 code semll](https://wikidocs.net/597)


**지역변수 vs 전역변수**
+ 전역변수 : 전역에서 사용하는 데이터를 담는 변수, 어디서든 접근해서 사용 가능
+ 지역변수 : 특정 영역에서만 사용할 수 있는 변수, 주로 함수 내부에 만들어지는 변수
+ 지역변수와 전역변수는 만들어지고 없어지는 생명주기가 다르다.

**매개변수가 있는 함수 만들기**
```js
function 함수이름([매개변수1, 매개변수2, ... ) {
	// 실행구문
}
```
**arguments**
+ 매개변수의 모든 정보가 담겨있는 객체
+ 배열은 아니지만 배열처럼 사용가능
+ 매개변수의 개수는 arguments의 length 프로퍼티를 이용하면 알 수 있다

![enter image description here](https://i.imgur.com/iTYxOM2.png)

[참고 코드](https://jsbin.com/cidideziyo/edit?html,js,output)

**리턴값이 있는 함수 만들기**
```js
function 함수이름([매개변수1, 매개변수2, ... ) {
	// 실행구문
	return 리턴값;
}
```
**return문의 또 다른 용도**
return은 함수를 빠져나오는 용도로도 사용 가능

**함수 이름 만들 때 주의 사항**
+ 숫자로 시작하면 안되요
+ 대소문자 구분
+ 낙타표기법

[Airbnb JavaScript 스타일 가이드 Naming Conventions](https://github.com/tipjs/javascript-style-guide#22.1)

### 함수 기능
+ 함수의 대표 기능
+ 중복코드 제거 및 코드 재사용성
+ 구조 나누기

[함수를 잘 만드는 방법](http://guslabview.tistory.com/90)  
[소프트웨어 공학센터 클린코드 Part 1 (PDF 다운로드)](https://drive.google.com/open?id=0B5mjQwLW3aPEbzA1aGhpY1lGVkU)




### 참조 사이트
[반복문의 종류](https://developer.mozilla.org/ko/docs/Web/JavaScript/Guide/Loops_and_iteration)  
[For...of와 for...in의 차이](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Statements/for...of)