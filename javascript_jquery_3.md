# 자바스크립트 코어 라이브러리
## 타이머(Timer)
자바스크립트 코드는 일반적으로 동기적으로 실행된다.  
그러나 timer를 사용하여 코드 실행을 지연시키는 방법을 제공한다.  

아래는 자바스크립트에서 제공하는 자주사용되는 타이머 관련 함수이다.
+ setTimeout : 특정 밀리초(1000분의 1초)만큼 시간이 경과한 후에 실행될 함수를 등록한다.
+ clearTimeout : 등록한 함수를 취소하는데 사용된다.

+ setInterval : 특정 밀리초(1000분의 1초) 간격에 걸쳐 반복적으로 실행될 함수를 등록한다.
+ clearInterval : setInterval을 통해 등록한 함수 취소하는데 사용된다.

setTimeout()/setInterval()은 취소가 가능하도록 함수 호출시 timeoutID(0이 아닌 숫자 값)를 반환하며,
반환된 timeoutID를 이용해 타이머를 취소할 수 있다.

setTimeout()과 setInterval()는 같은 ID 공간을 공유하기 때문에, clearTimeout()과 clearInterval() 둘 중 어느 것을 사용해도 기술적으로 동일하게 동작한다.

[타이머 기본 예제](https://goo.gl/HvYnsj)  
[타이머 응용 예제](https://goo.gl/a26HQj)  
[타이머 클로저로 동작하기](https://goo.gl/ZS4cdd)   

## Math
Math 객체는 수학적인 상수들과 함수들을 위한 프로퍼티들과 메서드들을 가지는 내장객체이다.

### 1) Math.max()
max() 함수는 가장 큰 수를 반환한다.

```js
Math.max(n1, n2, n3, ..., nX)
```
```js
Math.max(10, 20);   //  20
Math.max(-10, -20); // -10
Math.max(-10, 20);  //  20
```

### 2) Math.min()
min() 함수는 가장 작은 수를 반환한다.

```js
Math.min(n1, n2, n3, ..., nX)
```
```js
Math.min(5, 10); // 5
Math.min(0, 150, 30, 20, 38);  // 0
```

### 3) Math.random()
random() 함수는 0(포함)과 1(불포함)사이의 랜덤한 숫자를 반환한다.
```
0.9155385791155863
0.7180965057937301
0.6913863084825393
0.24013469294573042
```
```js
// min(포함)과 max(불포함)사이의 랜덤한 값을 만드는 방법
// floor()는 소수점 아래자리를 버리는 함수
Math.floor(Math.random() * (max - min)) + min;
```

[Math.Random()](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Global_Objects/Math/random)

### 4) Math.pow()
pow() 함수는 지정한 값의 거듭제곱의 결과를 반환한다.

```js
Math.pow(x, y)
```
```js
Math.pow(3, 3);  // 27
Math.pow(-3, 3); // -27
Math.pow(2, 4);  // 16
```

### 5) Math.sqrt()
sqrt() 함수는 지정한 값의 제곱근 결과를 반환한다.
```js
Math.sqrt(x)
```
```js
Math.sqrt(9);   // 3
Math.sqrt(64);  // 8
```
