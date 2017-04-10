
# 복습
### 함수를 사용하는 이유를 알고 있나요?
+ 반복되는 코드를 한곳에 모을 수 있다.
+ 변수의 범위를 제한할 수 있다.
+ 여러 함수로 분할하여 코드를 구조화할 수 있다.

### 지역변수와 전역변수를 이해하고 있나요?
+ 지역 변수 : 선언된 범위 내에서 사용 가능한 변수  
+ 전역 변수 : 프로그램 전체에서 사용 가능한 변수  

### 매개변수가 있는 함수를 만들 수 있나요?
```js
var func = function(a, b, c) { };
```

### 리턴값이 있는 함수를 만들 수 있나요?
```js
var func = function(a, b, c) { 
    return true;
};
```

### 중첩함수를 만들 수 있나요? 
```js
var foo = function(a, b) {
    var bar = function(c, d) {
    }
}
```

### 콜백함수를 이해하고 있나요?
```js
var foo = function (callback) {
    /* ... */
    callback();
}

foo(function() { 
    console.log('I am callback');
});
```

### 클로저를 이해하고 있나요?
[클로저 타이머](https://goo.gl/3g741g)

### 함수를 이용해 간단한 탭메뉴를 만들수 있나요?  
[탭메뉴 실습(DOM)](https://goo.gl/uNkf0n)  
[탭메뉴 실습(jQuery)](https://goo.gl/H5JUXp)
