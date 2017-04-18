# 디자인 패턴 실용 - 모듈 패턴

### 용도
자바스크립트의 소스를 모듈 단위로 관리하거나 라이브러리 등을 만들 때 사용

### 활용
서버 개발, 라이브러리, API 개발

### 장점
파일 단위로 관리할 수 있도록 자바스크립트를 모듈화해주고, 단위 테스트를 모듈 단위로 실행할 수 있도록 하여 시험 계획에도 도움이 된다. 또한, 
글로벌 변수나 함수들을 최소화함으로써, 다른 자바스크립트 라이브러리나 소스를 가져다 쓸 때 충돌이 일어날 확률을 최소화한다.  
또한, 모듈 단위로 소스를 개발하면 각 모듈 간의 의존성을 최소화하거나 의존성을 파악하기 쉽다. 따라서 장기적이고 규모가 큰 자바스크립트 프로젝트를 관리하기가 좋다. 더 나아가 만약 자바스크립트 라이브러리나 API 등을 개발하여 다른 개발자들에게 제공할 때, 이를 활용하는 개발자들이 모듈 단위로 함수나 변수들의 활용도를 예측할 수 있는 네임스페이스로도 활용할 수 있다.

### 기본 패턴
```js
(function (window) {
  
  var myLibrary = {
    helloWorld: function() {
      console.log("Hello World!");
    },
    hello: {
        world: function () {
        console.log("Hello Module!!");
      }
    }
  };
  
 window.myLibrary = myLibrary;
}(window));

myLibrary.helloWorld();
myLibrary.hello.world();

// 글로벌 변수에 할당하는 형태
var myLibrary = (function (window) {
    var myLibrary = {
      // ...
    };
  
  return myLibrary;
}(window));

// 글로벌 변수에 객체표현식으로 할당하는 형태
var myLibrary = (function (window) {
  return {
      // ...
  };
}(window));
```
[Example](https://goo.gl/fX8cRi)

```js
// 구글의 모듈 패턴 활용 예
var latlng = new google.maps.LatLng(-34.397, 150.644);
var map = new google.maps.Map(document.getElementById("canvas"), {center: latlng});
```

### 네임스페이스 생성 방법
복잡한 자바스크립트의 라이브러리에서 특정 회사나 라이브러리 용도를 명확하게 구분하고자 할 때 모듈 패턴을 확장하여 네임스페이스로 활용하는 것이 일반적이다. 네임스페이스로 큰 단위의 프로젝트를 수행할 때는 아래와 같은 방식의 방어적인 프로그래밍이 유용하다.

```js
// 자바스크립트에서 네임스페이스 생성 방법
(function (windows, undefined) {
  var _myLibrary = window.myLibrary;
  if (!_myLibrary) {
    _myLibrary = {};
  }
  
  if (!_myLibrary.unikys) {
    _myLibrary.unikys = {};
  }
  
  _myLibrary.unikys.sayHello = function() {
    console.log("Hello, my name is Unikys");
  }
  
  window.myLibrary = _myLibrary;
}(window));
```
