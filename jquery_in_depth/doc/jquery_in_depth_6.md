# 유틸리티 함수와 지연 객체
유틸리티 함수는 jQuery 함수의 정적 메서드처럼 사용한다.

### 배열과 객체 관련 함수
함수 | 설명
---------|----------
$.grep() | 배열의 내용을 콜백 함수를 이용해 필터링한다.<br>`$.grep(arr, callback)`<br>`$.grep(arr, callback, invert)`
$.makeArray() | 객체를 배열로 변환한다.<br>`$.makeArray(obj)`
$.map() | 배열 또는 객체의 내용에 대해 콜백 함수를 이용해 새로운 배열을 생성한다.<br>`$.map(arr, callback)`<br>`$.amp(obj, callback)`
$.inArray() | 전달한 값이 배열 안에 존재한다면 인덱스 번호를 리턴한다.<br>`$.inArray(val, arr)`<br>`$.inArray(val, arr, fromIndex)`
$.uniqueSort() | 배열 안에서 중복된 값을 제거하고 정렬한다.<br>jQuery 2.x까지는 $.unique() 함수를 사용했다.<br>`$.uniqueSort(arr)`

### 타입 관련 함수
함수 | 설명
---------|----------
$.isArray(obj) | 객체가 배열인지 확인한다.<br>유사 배열은 false 리턴한다.
$.isFunction(obj) | 객체가 함수인지를 확인한다.
$.isEmptyObject(obj) | 객체가 속성을 하나도 포함하지<br>않은 빈 객체인지 확인한다.
$.isPlainObject(obj) | 객체가 Plain Object인지를 확인한다.<br>Plain Object는 객체 리터럴 또는 Object 생성자 함수로 만들어진 객체를 의미한다.
$.isWindow(obj) | 객체가 Window 객체인지를 확인한다.
$.isNumeric(value) | 인자로 전달한 값이 숫자로 변환<br>가능한 형식인지를 확인한다.
$.isXMLDoc(obj) | 인자로 전달한 객체가 XML 문서 형식인지를 확인한다.
$.type(obj) | 객체 타입을 문자열로 리턴한다.<br>내장 객체(`date`, `regexp`,...) 타입도 리턴한다.

### 기타 함수
함수 | 설명
---------|----------
$.now() | 현재 시간 정보를 1970.1.1(epoch)로 부터<br>현재까지 흐른 시간을 밀리초 단위로 표현한 값을 리턴한다.
$.trim() | 전달한 문자열의 앞뒤 공백 문자를 제거한다.
$.noop() | 비어있는 함수를 리턴한다.<br>아무것도 수행할 수 없는 함수이다.
$.noConflict() | `$` 식별자를 사용하지 않도록 한다.<br>이 함수를 호출하면 `jQuery` 식별자만 사용할 수 있다.
$.proxy() | 특정한 함수에 바인딩 되는 this를 지정할 수 있는 기능을 제공한다.<br>리턴값은 this가 새롭게 바인딩된 함수이다.