# 함수 중급
### 변수와 함수와의 관계
**1. 변수에 함수 저장하기**  
함수도 변수에 넣을 수 있는 데이터 값이다.
```javascript
function hello(name) { };
var func = hello;
```

**2. 매개변수 값으로 함수 사용하기**  
매개변수 역시 변수이기 때문에 매개변수 값으로 함수를 사용할 수 있다.
```javascript
function hello(name) { };
function execute(func) {
	func();
}

excute(hello);
```

**3. 리턴값으로 함수 사용하기**  
함수는  어떤 값이든 리턴할 수 있다. 이는 리턴 값으로 함수를 사용할 수 있다는 의미이다.

>  **1급 객체(First class object)란**
> + 다음과 같은 조건을 만족하는  객체
> + 변수나 데이터 구조안에 담을 수 있다.
> + 파라미터로 전달 할 수 있다.
> + 반환값(return value)으로 사용할 수 있다.
> + 할당에 사용된 이름과 관계없이 고유한 구별이 가능하다.
> + 동적으로 프로퍼티 할당이 가능하다.

[1급 함수](https://goo.gl/wrmVqh)  
[1급 객체](https://goo.gl/zLqrkC)  
[함수가 1급 객체인것이 중요한 이유](http://bestalign.github.io/2015/10/18/first-class-object/)
### 함수 리터럴과 익명 함수

**1. 리터럴이란?**  
원시라는 뜻을 가지고 있으며 문자로 그대로라는 의미이다. 
특정 문법을 일컫는 말이 아니라 문자 그 자체를 의미하므로 리터럴이란 단어가 붙는다면
'값 자체'라고 이해하면된다.
(함수 리터럴의 경우 함수 값 자체, 문자 리터럴은 문자 값 자체)

```javascript
var v = 12 // 숫자 12
var v = 1.2 // 숫자 1.2
var v = "hello world" // 문자열
var v = 'man' // 문자열
var v = true // 불리언 값
var v = /javascript/gi // 정규 표현식
var v = null // 객체가 존재하지 않음
var v = {x:1,y:2} // 객체 초기자
var v = [1,2,3,4,5] // 배열 초기자
```

[리터럴](https://goo.gl/a9BjTY)  

**2. 함수 리터럴이란?**  
함수 역시 리터럴 방식으로 함수를 만드는 방법을 제공한다.
```javascript
var hello = function(name) { };
```

**익명함수**  
함수 리터럴 방식으로 만들어진 이름없는 함수를 말한다.
```javascript
// Anonymous
var sum = function(num1, num2) {
  return num1 + num2;
};
```

**익명함수 vs. 일반 함수**
+ 익명함수를 사용하는 경우 : 함수를 재사용하지 않을 경우
+ 일반 함수를 사용하는 경우 :  함수를 재사용하는 경우

[일반함수 vs 이름있는 함수 선언](https://goo.gl/DN9PBQ)  
[일반함수 vs 이름있는 함수 사용](https://goo.gl/vOq4Ee)

![enter image description here](http://imagemap-generator.dariodomi.de/uploads/170316_023628_958f9f890ec3ff15.png)

![enter image description here](http://imagemap-generator.dariodomi.de/uploads/170316_023813_846dec5a8d1f77sP.png)

### 참조  
https://www.bryanbraun.com/2014/11/27/every-possible-way-to-define-a-javascript-function/  
https://learn.javascript.info/function-object  

**3. 함수 정의 방법 4가지**  
+ function 키워드를 이용하는 방법
```javascript
function 함수이름([매개변수1,...]) {
	return 반환값;
}
```
+ 함수 리터럴을 이용하는 방법
```js
var 변수이름 = function ([매개변수1,...]) {
	return 반환값;
}
```
+ Function 객체를 이용하는 방법
```javascript
var 함수이름 = new Function([매개변수1,...]) {
	return 반환값;
}
```
+ 익명 함수 확장을 이용해 정의하는 방법
```javascript
(function ([매개변수1,...]) {
	return 반환값;
})();
```
> 재사용이 아닌 다른 함수간의 충돌을 막기 위해서 사용  
> [IIFE (Immediately-invoked function expression)](http://chanlee.github.io/2014/01/11/understand-javascript-iife/)


**4. 함수 종류**  
함수는 크게 두 가지 분류로 나눌 수 있다.  
+ 사용자 정의 함수
+ 자바스크립트 코어 함수

**5. 중첩 함수**  
중첩 함수의 사용 용도  
+ 내부 전용 함수 : 함수 내부에서만 지역적으로 사용 하는 경우
+ 중복 코드 또는 코드 그룹화 : 함수 내부의 커다란 기능이나 중복 코드를 내부에서 재사용할 때
> 중첩함수는 중첩함수를 포함하고 있는 함수의 지역변수에 접근해서 사용할 수 있다.

**6. 콜백 함수**  
+ 함수 내부의 처리 결과값을 함수 외부로 내보낼때 주로 사용

**동기 vs. 비동기**
+ 동기 : 일반적으로 함수가 호출된 후 끝날때 까지 다음 구문을 실행하지 않고 대기하고 있는 경우  
+ 비동기 : 함수가 호출된 후 끝날때 까지 대기하지 않고 바로 다음 구문을 실행하는 경우

**콜백함수의 사용 방법**
+ 이벤트 리스너로 사용
```javascript
$("#btnStart").click(function() {
	alert("클릭되었습니다.");
}
```
+ 타이머 실행 함수로 사용
```javascript
setInterval(function() {
	alert("1초마다 한번씩 실행되요");
}
```
+ Ajax 결과값을 받을 때 사용
```javascript
$.get("http://www.webdongne.com/test.php", function() {
	alert("정상적으로 서버 통신");
}
```
+ jQuery 애니메이션 완료
```javascript
$("#target").animate({
	left:100,
	opacity:1
}, 2000, "easeOutQuint", function() {
	alert("애니메이션 완료");
});
```
[Callback(콜백)](https://ko.wikipedia.org/wiki/%EC%BD%9C%EB%B0%B1)  

**7. 클로저**  
클로저는 함수 내부에 만든 지역변수가 사라지지 않고 계속 값을 유지하고 있는 상태를 말한다.  
연관 있는 변수와 기능을 하나의 함수로 묶어 독립적으로 실행이 가능하고, 함수 내부에 데이터가 만들어지기 때문에 private 데이터를 만들 수 있다.  
클로저는 일반적으로 객체를 사용하는 모든 부분에서 유용하게 사용할 수 있는 방법이다.
 
[클로저 예제](https://goo.gl/AwXqba)

참조
[Closures are not magic](http://renderedtext.com/blog/2015/11/18/closures-are-not-magic/)


