# 자바스크립트 변수
### 자바스크립트 기본형과 typeof
자바스크립트 변수들은 기본적으로 모든 형태를 수용할 수 있도록 형(type)에 대한 제약이 없다.  
특정 변수가 어떤 형태인지 확인하는 연산자로는 typeof가 있다.

```js
typeof null; // === "object"
```

null 값이 object를 반환하는 이유는 null은 기본형이지만 개발 당시 다른 언어들과 마찬가지로
null이면 0값을 가지는 객체로 취급하여 "object"를 반환하도록 개발했기 때문이다.

> ECMAScript 2016 12.5.5 [The typeof Operator](https://www.ecma-international.org/ecma-262/7.0/#sec-typeof-operator)

### new String("")과 "", 그리고 String("")의 차이
객체에 대하여 어떠한 객체인지 확인하는 instanceof 연산자가 있다.
instanceof 연산자는 기본형에 대해서는 동작하지 않는다.

```js
var color1 = new String("red");
var color2 = "red";

color1 == color2; // true 
color1 instanceof String; // true
color2 instanceof String; // false
color2 instanceof Object; // false

color1 === color2; // false
color1.constructor === String; // true
color2.constructor === String; // true
```

`==` 연산자로 비교시에는 형변환이 일어나서 같은 값으로 판단하지만 `===` 연산자를 사용하면 엄격한 비교를 수행해서
다른값으로 판단한다. color1은 String의 인스턴스이고 color2는 기본형이므로 서로 다르다는 결과가 나온다.  

두 변수의 constructor 속성을 살펴보면 둘다 String이라고 나오는데, `color2`의 생성자가 String인 이유는 `color2.constructor`를 
연산할 때 내부적으로 형변환이 일어난 다음에 `constructor`에 접근하기 때문이다.  
속성으로 접근하는 경우 내부적으로 `GetValue`를 통해 값을 참조하는데, `GetValue`에서 기본형인 base에 대해서 속성값을 가져올 때 `ToObject`를 사용해서 기본형을 객체로 변경해서
가져온다. 기본형 문자열을 `ToObject`함수의 인자로 넘겨주면 `String`은 String 객체를 생성한 뒤 입력값을 설정하여 반환한다.  
따라서, 새로운 String 객체가 생성되어 반환되므로 `color2`의 속성에 접근하면 내부적으로는 String 객체로 변환된다.

> ECMAScript 2016 6.2.3.1 [GetValue](https://www.ecma-international.org/ecma-262/7.0/#sec-getvalue)  
> ECMAScript 2016 7.1.13 [ToObject ( argument )](https://www.ecma-international.org/ecma-262/7.0/#sec-toobject)  

문자열 생성 방법에도 차이가 있다.
```js
var color1 = new String("red");
var color2 = "red";
var color3 = String("red");

console.log(color1 instanceof String); // true
console.log(color2 instanceof String); // false
console.log(color3 instanceof String); // false

console.log(typeof color1) // object
console.log(typeof color2) // string
console.log(typeof color3) // string
```

String 함수호출은 내부적으로 ToString() 호출해서 값을 반환하는데 ToString()은 입력 인자가 기본형인 `String`일 경우 인자를 그대로 반환하게 되어 있다.
따라서 `String("red")`는 문자열 기본형인 `"red"`와 동일하다는 것을 알 수 있다.

> ECMAScript 2016 21.1.1.1 [String](https://www.ecma-international.org/ecma-262/7.0/#sec-string-constructor-string-value)  
> ECMAScript 2016 7.1.12 [ToString ( argument )](https://www.ecma-international.org/ecma-262/7.0/#sec-tostring)  

### 글로벌 변수

