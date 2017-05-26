# 자바스크립트 내용 정리

## 데이터 타입
### 원시(기본) 타입(primitive type)
Type| Value
---------|----------
 Boolean | true `||` false
 Number | 정수 || 실수
 String | "문자열"
 Null | null
 Undefined | undefined

원시 타입은 실제 값을 변수에 저장한다.
비교시 실제 값을 가지고 비교한다.
모든 원시 타입은 값을 표현하는 리터럴 형식이 있다.

> 리터럴 : 코드에 직접 입력된 문자열이나 숫자처럼 변수에 저장되지 않은 값. 값 자체

### 참조 타입(reference type)
- Object
- Array

참조 타입은 할당된 변수에 값을 직접 저장하지 않는다.
참조 타입은 실제 값이 있는 메모리상 위치를 참조하고 있다.
모든 참조 타입도 값을 표현하는 리터럴 형식이 있다.

[예제](https://goo.gl/vYEu5D)

### 참조 타입의 복사 (얕은 복사와 깊은 복사)
참조 타입을 새로운 변수에 복사하는 방법은 얕은복사(Shallow Copy)와 깊은복사(Deep Copy) 두 가지가 있다.

얕은 복사는 1-depth에 해당하는 속성 값만 복사하는 방법이다.
따라서, 내부 속성에 참조 타입 변수가 있는 경우 외부에서 참조 값을 변경하면 원본 변수의 속성도 변경된다.

깊은 복사는 모든 속성을 복사하여 원본과 완전히 분리되는 완전한 복사본을 만드는 방법이다.

[예제](https://goo.gl/ajKikw)


## 함수
### 함수 생성 방식
- 함수 선언문 방식 (function statement)
```js
function add(x, y) { return x + y; }
```

- 함수 표현식 방식 (function expression)
  + 함수도 하나의 값으로 취급되므로 할당이 가능하다.  
  + 표현식의 경우 일반적으로 함수 이름을 사용하지 않는데, 이를 익명 함수 표현식이라 한다.

```js
var add = function (x, y) { return x + y; } // 함수 리터럴
```

- Function() 생성자 함수 사용 방식
  + 일반적으로 사용하지 않는 방식
```js
var add = new Function('x', 'y', 'return x + y');
```

### 함수도 객체다
- 자바스크립트는 함수도 객체다. 따라서 속성(property)을 추가/삭제 할 수 있다.
- 일반 객체는 아래와 같은 동작이 가능하다.
   + 리터럴에 의한 생성
   + 변수나 배열의 요소, 객체의 프로퍼티 등에 할당 가능
   + 함수의 인자로 전달 가능
   + 함수의 리턴값으로 리턴 가능
   + 동적으로 프로퍼티를 생성 및 할당 기능
    
이 같은 특징으로 자바스크립트에서는 함수를 [[일급 객체(First Class)]] 라고 부른다.  
일급 객체는 위에 나열한 기능을 모두 만족하는 객체를 말한다.  

> **1급 객체(First class object)의 조건**
> + 변수나 데이터 구조안에 담을 수 있다.
> + 파라미터로 전달 할 수 있다.
> + 반환값(return value)으로 사용할 수 있다.
> + 할당에 사용된 이름과 관계없이 고유한 구별이 가능하다.
> + 동적으로 프로퍼티 할당이 가능하다.

+ 변수, 프로퍼티의 값으로 할당
```js
var foo = function () { return 100; }; // 변수에 할당
var obj = {};
obj.baz = function() { return 200; }; // 프로퍼티에 할당
```

+ 함수 인자로 전달
```js
var foo = function(func) { func(); };
foo(function() { console.log('bar'); });
```

+ 리턴값으로 활용
```js
var foo = function() { 
    return function () {
        console.log('this function is the return value');
    };
};

var bar = foo();
bar();
```

### 함수의 다양한 형태
- 콜백 함수
함수를 등록하거나 이벤트가 발생하는등 특정 시점에 도달했을때 호출되도록 하는 함수
이벤트 리스너 형태로 사용
```js
function doSomething(callback) {
    // ...

    // Call the callback
    callback('stuff', 'goes', 'here');
}

function foo(a, b, c) {
    // I'm the callback
    alert(a + " " + b + " " + c);
}

doSomething(foo);
```
[자바스크립트 콜백 함수 이해하기](http://yubylab.tistory.com/entry/%EC%9E%90%EB%B0%94%EC%8A%A4%ED%81%AC%EB%A6%BD%ED%8A%B8%EC%9D%98-%EC%BD%9C%EB%B0%B1%ED%95%A8%EC%88%98-%EC%9D%B4%ED%95%B4%ED%95%98%EA%B8%B0)
  
- 내부(중첩) 함수
함수 코드 내부에 또 다시 함수를 정의하여 사용하는 함수  
함수 내부에서만 지역적으로 사용 하는 경우나 중복 코드를 내부에서 재사용할 때 사용  
```js
function A(){
var a = "1";
  function B(){
    var b = "2";
  }
}
```
  
- 즉시 실행 함수 ([IIFE:Immediately-invoked function expression](http://chanlee.github.io/2014/01/11/understand-javascript-iife/))
함수를 정의함과 동시에 실행하는 함수  
최초에 한번의 실행만을 필요로 하는 초기화 코드 부분에 사용
변수를 전역으로 선언하는것을 피하기 위해 라이브러리 구현시 사용

```js
// 권장 (더글라스 클락포트)
(function() {
    init();
}());

(function() {
    init();
})();
```

### 함수 vs. 메소드
함수와 메소드는 일련의 동작과, 표현방식, 구현도 동일하다.  
하지만 메소드는 객체가 가지고 있는 동작이다.  
메소드를 수행하기 위해서는 해당 메소드를 가지고 있는 객체를 통해서만 수행 가능하다.  

> 클래스 : 객체를 정의하기 위한 문법
> 객체(실체화 되기전) : 인스턴스(실체화 된 후) 
> 객체의 인스턴스화 : 객체를 실제 사용가능하도록 만듬 (``` new Object(); ```)
> 객체의 속성 / 프로퍼티 : 멤버 함수(메소드), 멤버 변수

## 호이스팅
http://asfirstalways.tistory.com/197
http://www.nextree.co.kr/p7363/

## 실행 컨텍스트
http://www.nextree.co.kr/p7363/
https://github.com/KyusungDev/JSStudy/wiki/inside_javascript_3
## 스코프

## 클로저

## this
- 전역 컨텍스트에서의 this
- 함수 내부에서의 this
- 메소드 호출시의 this
- 명시적인 this 바인딩
- 콜백함수에서의 this
- 생성자함수에서의 this
- 지역함수에서의 this의 문제점과 우회법

## prototype

## prototype chaining을 활용한 class 구현

Lexical Scoping은 다른 말로 Static Scoping이라고도 합니다.
한 변수의 스코프가 그 변수가 정의된 블럭 내부에서만 유효한
변수 참조 방법을 말합니다.
다음 예제를 컴파일해 보시면..