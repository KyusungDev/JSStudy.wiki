# jQuery 플러그인 제작
## jQuery 확장 소개
### jQuery 확장 요소의 종류
1) 유틸리티  
    코딩에 도움을 주는 기능들을 의미한다.  
    사용법은 주로 jQuery 인스턴스를 생성하지 않고 다음과 같이 jQuery 클래스에 직접 접근해서 사용합니다.  
```js
jQuery.유틸리티();

$.유틸리티();
```

2) 플러그인  
    노드를 다루는 특정 기능을 재사용하고자 할 때 사용하는 포장 기능이다.  
    사용법은 주로 다음과 같이 jQuery 객체를 생성한 후에 사용한다.
```js
$("선택자").플러그인(옵션);

var $결과 = $("선택자");
$결과.플러그인(옵션);
```

## jQuery 유틸리티 만들기
### 자주 사용하는 유틸리티  
- **trim()**  
문자열에 시작과 끝에 있는 공백을 제거한다.

- **index()**  
일치하는 요소중에 주어진 요소를 찾는다.

- **proxy()**  
함수 내부의 this를 특정 객체로 변환한다.  

    > [this에서 발생하는 문제](https://goo.gl/XG8Y8Q)  
    > [문제 해결 방법](https://goo.gl/vtGLIk)  
    > [Function.prototype.bind](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Global_Objects/Function/bind)  
    > [JavaScript 프록시(Proxy)](https://hyunseob.github.io/2016/08/17/javascript-proxy/)  

- **extend()**  
두개 이상의 객체의 내용을 첫번째 객체로 병합한다.  
    > [jQuery.extend()](http://api.jquery.com/jQuery.extend/)  

- **data()**
해당 엘리먼트에 Javascript Type의 value를 로 저장하거나 저장되어있는 데이터를 읽어온다.  
    > [jQuery: data() 이해와 활용](http://www.nextree.co.kr/p10155/)

> [jQuery Utilities](https://api.jquery.com/category/utilities/)  
> [jQuery Utilities (Tutorialspoint)](https://www.tutorialspoint.com/jquery/jquery-utilities.htm)  


## jQuery 플러그인 만들기
특정 기능을 재사용하고자 할 때 사용하는 포장 기능이다.

**플러그인 구조**
```js
(function($) {
    $.fn.플러그인이름 = function(속성 값) {
        this.each(function(index) {

        }
        return this;
    }
})(jQuery)
```

jQuery 플러그인은 jQuery 클래스의 fn이란 곳에 플러그인을 만든다.  
여기서 fn은 prototype을 줄여 쓴 닉네임일 뿐이다.  
jQuery 플러그인은 모두 jQuery의 인스턴스 메서드일 뿐이다.  
  
[실습 예제](https://goo.gl/1zxwBh)
