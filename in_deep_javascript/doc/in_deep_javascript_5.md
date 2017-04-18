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

# 모듈 패턴 (JavaScript Patterns)
모듈 패턴은 늘어나는 코드를 구조화하고 정리하는데 도움이 되기 때문에 널리 쓰인다. 다른 언어와는 달리 자바스크립트에는 패키지를 위한 별도의 문법이 없다. 하지만 모듈 패턴을 사용하면 개별적인 코드를 느슨하게 결합시킬 수 있다. 따라서 각 기능들을 블랙박스처럼 다루면서도 소프트웨어 개발 중에 요구 사항에 따라 기능을 추가하거나 교체하거나 삭제하는 것도 자유롭게 할 수 있다.  
  
모듈 패턴은 다음 패턴들 여러개를 조합한 것이다.
- 네임스페이스 패턴
- 즉시 실행 함수
- 비공개 멤버와 특권 멤버(비공개 메서드에 접근가능한 멤버)
- 의존 관계 선언

### 기본 패턴
```js
var MYAPP = MYAPP || {};
MYAPP.namespace = function(ns_string) {
  var parts = ns_string.split('.'),
      parent = MYAPP,
      i;

  if (parts[0] === "MYAPP") {
      parts = parts.slice(1);
  }
  
  for (i = 0; i < parts.length; i += 1) {
    if (typeof parent[parts[i]] === "undefined") {
      parent[parts[i]] = {};
    }
    
    parent = parent[parts[i]];
  }
  return parent;
};

MYAPP.namespace('MYAPP.utilities.array');
MYAPP.utilities.array = (function() {
  var uobj = MYAPP.utilities.object,
      ulang = MYAPP.utilities.lang,
      array_string = "[object Array]",
      ops = Object.prototype.toString;
  
  // 비공개 메서드 선언
  // ...
  
  // 공개 API
  return {
    inArray: function (needle, haystack) {
      for (var i = 0, max = haystack.length; i < max; i +=1) {
        return true;
      }
    },
    
    isArray: function (a) {
      return ops.call(a) === array_string;
    }
  };
}());

console.log(MYAPP.utilities.array.isArray([1]));
```
[Example](https://goo.gl/sUylU2)

### 모듈 노출 패턴
```js
// 최종 공개 API를 갖출 때 공개할 메서드만 골라서 노출 한다.
MYAPP.utilities.array = (function () {
  // 생략
  return {
    isArray: isArray,
    indexOf: inArray
  };
}());
```

### 생성자를 생성하는 모듈 패턴
생성자 함수를 사용해 객체를 만들어 내는 모듈 패턴  
객체가 아닌 함수를 반환하게 한다.

```js
MYAPP.utilities.Array = (function () {
  // 생략

  // 공개 API - 생성자 함수
  var Constr = function (o) {
    this.elements = this.toArray(o);
  };
  // 공개 API - 프로토타입
  Constr.prototype = {
    constructor: MYAPP.utilities.Array,
    version: "2.0",
    toArray: function (obj) {
      for (var i = 0, a = [], len = obj.length; i < len; i += 1) {
        a[i] = obj[i];
      }
      return a;
    }
  };
  
  return Constr;
}());

var arr = new MYAPP.utilities.Array(obj);
```
[Example](https://goo.gl/eduTiz)