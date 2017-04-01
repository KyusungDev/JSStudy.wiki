#자바스크립트의 스코프와 클로저
## 스코프
### 스코프란
스코프(scope)란 현재 위치에서 볼 수 있는 변수들의 범위를 뜻한다.  
어떠한 변수가 스코프안에 선언되어 있으면 해당 스코프 안에서는 변수에 접근해서 읽거나 쓸수 있고,
스코프 밖에서는 해당 변수에 접근할 수 없다.

![](https://github.com/KyusungDev/JSStudy/wiki/javascript/books/in_deep_javascript/in_deep_javascript_1_1.png)  

### 스코프의 함정
[스코프 생성시 발생하는 문제 예제](https://goo.gl/nXplQ5)  
예제에서 발생하는 문제는 스코프가 생성되고 유지되는 방법 때문에 생기는 것이다.
이 문제는 다른 언어와는 다른 자바스크립트의 특징 때문에 발생하는 것으로, 자바스크립트의 스코프와 클로저에 대해서 잘 알아야 하는 이유가 여기에 있다.

![생성되는 스코프 체인](https://github.com/KyusungDev/JSStudy/wiki/javascript/books/in_deep_javascript/in_deep_javascript_1_2.png)  
foo-loop를 돌면서 addEventListener()로 콜백 함수를 설정할 때 익명함수가 선언되면서 이때부터 스코프가 생성되어
스코프 체인(scope-chain)을 만들게 된다. 각 <div>의 클릭 이벤트에 설정되었던 콜백 함수들은 모두 같은 스코프의 변수인 i를 참조한다. 3번째 루프를 돌고나서 마지막에 i++가 되고나면 변수 i의 값이 3이 되면서 최종적으로 모든 콜백 함수들은 값이 3인 i를 참조한다. 그리고 나중에 클릭 이벤트가 일어나면 alert() 함수는 값이 3인 i를 참조하게 되어 모두 똑같이 "You clicked div #3"을 출력하는 것이다.

### 스코프의 생성
[for-loop 블록 스코프 시험 예제](https://goo.gl/2FP1WP)  
예제와 같이 자바스크립트는 모든 값에 접근이 가능하다. 이처럼 자바스크립트는 다른 언어와 달리 일반적인 블록 스코프를 따르지 않는다. **자바스크립트는 특정 구문이 실행될 때 스코프를 새로 만들어서 스코프 체인을 생성하게 된다.**  

**자바스크립트에서 스코프를 생성하는 구문**
+ function
+ with
+ catch

**1) function**  
[function 블록 스코프 시험 예제](https://goo.gl/2sxfcb)

**2) catch**  
catch는 내부로 전달되는 파라미터는 블록 내부에서만 접근가능하고, 외부에서는 접근할 수 없다.  
내부에서 선언된 변수는 외부에서 접근할 수 있다.  

**3) with** <span style="color:red">*(사용하지 말 것)*</span>  
with 구문은 파라미터로 받은 객체를 스코프체인에 추가하여 동작한다.
```js
with (object) {
    statement;
}
```
인자로 받은 object가 가지고 있는 변수들은 스코프 체인에 추가하여 해당 변수들을 로컬 변수처럼 사용할 수 있다.

[with를 이용한 문제 해결 예제]()

![생성되는 스코프 체인](https://github.com/KyusungDev/JSStudy/wiki/javascript/books/in_deep_javascript/in_deep_javascript_1_3.png)

**with구문을 사용하면 안되는 이유**
+ with 구문을 사용한 소스의 모호성
```js
function doSomething(value, obj) {
    with (obj) {
        console.log(value);
        value = "which scope is this?";
    }
}
```
value가 어떤 value를 말하는지 알기가 어렵다.
doSomething에서 사용하는 value이거나, obj 내부의 value이거나 둘중 하나인데, 이 부분을 확인하기 위해 obj의 구조부터 파악해야 하는 번거로움이 생긴다.
+ ECMAScript 6 표준에서 with 구문 제외
+ with 구문으로 DOM 스타일 설정 문제와 대안
```js
var s = document.getElementById("myDiv").style;
s.background = "yellow";
s.color = "red";
s.border = "1px solide black";
```
DOM의 하위 속성에는 자체적으로 변수를 가지고 있으면서 속성을 설정할 수 있다.



### 스코프의 지속성

## 클로저
### 클로저란

### 클로저 이해하기

### 클로저 활용 예

### 클로저의 단점
