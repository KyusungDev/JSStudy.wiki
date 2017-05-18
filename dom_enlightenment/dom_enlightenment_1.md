# dom.js 만들기 : jQuery 유사 DOM 라이브러리

### dom.js 개요
dom.js는 DOM 노드를 선택하고 무엇인가 수행하기 위한 라이브러리의 기반으로 생각하면 된다. dom.js 코드는 DOM에서 무엇인가를 선택한 후 어떤 작업을 수행한다는 측면에서 jQuery와 별반 다르지 않다. 

### 고유 범위 만들기
전역 범위로부터 dom.js 코드를 보호하기 위해서, 먼저 dom.js 코드가 전역 범위와의 충돌에 대한 위협 없이 실행 및 동작할 수 있도록 고유 범위를 만들 것이다. 

```js
(function(win) {

  var global = win;
  var doc = this.document;

})(window);
```

IIFE 내부에서는 window와 document 개체(doc)를 보다 빨리 접근할 수 있도록 이 개체들에 대한 참조를 설정한다.

### dom()과 GetOrMakeDom()을 생성하고 dom()과 GetOrMakeDom.prototype을 전역으로 노출시키기
jQuery에서 했던 것과 마찬가지로, 함수로 전달되는 매개변수를 기반으로 DOM 노드에 대해 체인화되고 래핑된 집합을 반환하는 함수를 만들 것이다. 

```js
(function(win) {

  var global = win;
  var doc = this.document;

  var dom = function (params, context) {
      return new GetOrMakeDom(params, context);
  };
  
  var GetOrMakeDom = function(params, context) {

  };

})(window);
```

IIFE에 의해 구성되는 private 범위 외부에서 dom() 함수가 접근/호출될 수 있게 하려면, 전역 범위에 해당 함수를 노출해야 한다. 전역 범위에 dom이라는 속성을 생성하고, 이 속성이 로컬 dom() 함수를 가리키게 함으로써 이를 수행할 수 있다.

```js
(function(win) {

  ...
  global.dom = dom;

})(window);
```

마지막으로 해야할 것은 GetOrMakeDom.prototype 속성을 전역 범위로 노출하는 것이다. jQuery와 마찬가지로 dom.fn으로부터 GetOrMakeDom.prototype으로 단축 경로를 제공할 것이다.

```js
(function(win) {

  ...
  dom.fn = GetOrMakeDom.prototype;

})(window);
```

이제 dom.fn에 연결되는 것은 실제로 GetOrMakeDom.prototype 개체의 속성이 되고, GetOrMakeDom 생성자 함수로부터 만들어지는 모든 개체 인스턴스에 대해 속성 찾아보기를 통해 상속된다.

### dom()에 전달되는 선택적인 Context 매개변수 생성하기
dom()이 호출될 때 GetOrMakeDom 함수도 호출되며, dom()에 전달된 매개변수가 그대로 전달된다. GetOrMakeDom 생성자가 호출될 때, 가장 먼저 해야 할 것은 컨텍스트를 결정하는 것이다. DOM에서 작업할 컨텍스트는 노드나 노드 자체에 대한 참조를 선택하는데 사용되는 선택자 문자열을 전달하여 설정할 수 있다. DOM() 함수에 컨텍스트를 전달하면, DOM 트리의 특정 브랜치에서 element 노드를 탐색하도록 제한할 수 있게 된다. 이 컨텍스트는 jQuery나 $함수에 전달되는 두 번째 매개변수와 거의 동일하다.

다음 코드에서는 전역 범위에서 발견되는 현재 문서로 컨텍스트의 기본 값을 설정한다. 컨텍스트 매개변수가 존재하면, 이 매개변수가 무엇인지 판별하고, 컨텍스트에 노드를 전달하거나 querySelectorAll()을 통해 노드를 선택한다.

```js
(function(win) {
  
  var global = win;
  var doc = this.document;
  var dom = function (params, context) {
    return new GetOrMakeDom(params, context);
  };

  var GetOrMakeDom = function(params, context) {
    var currentContext = doc;
    if (context) {
      if (context.nodeType) {
        currentContext = context;
      } else {
        currentContext = doc.querySelector(context);
      }
    }
  }

  global.dom = dom;
  dom.fn = GetOrMakeDom.prototype;
 
})(window);
```

## params를 기반으로 DOM 노드 참조를 가진 개체를 채워 반환
dom()에 전달된 후 getOrMakeDom()에 전달되는 params 매개변수의 형식은 다양하다. jQuery와 유사하게, 전달되는 값 형식은 다음 중 하나가 될 수 있다.
- CSS 선택자 문자열
- HTML 문자열
- Element 노드
- element 노드의 배열
- NodeList
- HTMLcollection
- dom() 개체 자신

params를 전달하면 결과적으로 DOM이나 document fragment 내의 노드에 대한 참조를 가진 체인화된 개체를 생성하게 된다. 

params의 문자열을 검증한 다음 params 값이 문자열인 경우 HTML을 포함하고 있는지 검사한다. 문자열이 HTML을 포함하고 있으면, document fragment가 생성되고 DOM 구조로 변환될 수 있도록 해당 문자열은 document frament 내에 포함된 `<div>`의 innerHTML 값으로 사용된다. HTML 문자열이 노드 트리로 변환되면, 초상위 노드에 접근하여 해당 구조에 대해 루프를 돌면서 노드에 대한 참조가 GetOrMakeDom이 생성하는 개체로 전달된다. 

다음 검사는 params가 단일 노드에 대한 참조인지를 검사하고, 이 경우 노드에 대한 참조를 개체로 감싸서 반환한다. 그렇지 않은 경우에는 params 값이 HTML 컬렉션, 노드 리스트, 문자열 선택자, 혹은 dom()에서 생성된 개체라고 단정할 수 있다. 문자열 선택자인 경우 currentContext에서 querySelectorAll() 메서드를 호출하여 노드 리스트가 생성된다. 문자열 선택자가 아닌 경우 HTML 컬레션, 노드 리스트, 배열, 개체에 대해 루프를 돌면서 노드 참조를 추출하고, 해당 참조를 GetOrMakeDom를 호출 시 반환되는 개체 내에 포함되는 값으로 사용한다.

```js
(function(win) {
  
  var global = win;
  var doc = this.document;
  var dom = function (params, context) {
    return new GetOrMakeDom(params, context);
  };
  
  var regXContainsTag = /^\s*<(\w+|!)[^>]*>/;
  
  var GetOrMakeDom = function(params, context) {
    var currentContext = doc;
    if (context) {
      if (context.nodeType) {
        currentContext = context;
      } else {
        currentContext = doc.querySelector(context);
      }
    }
    
    if (!params || params === '' ||
        typeof params === 'string' && params.trim() === ''){
      this.length = 0;
      return this;
    }
    
    // HTML 문자열
    if (typeof params === 'string' && regXContainsTag.test(params)) {
      var divElm = currentContext.createElement('div');
      divElm.className = 'hippo-doc-frag-wrapper';
      var docFrag = currentContext.createDocumentFragment();
      docFrag.appendChild(divElm);
      
      var queryDiv = docFrag.querySelector('div');
      queryDiv.innerHTML = params;
      
      var numberOfChildren = queryDiv.children.length;
      for (var z = 0; z < numberOfChildren; z++) {
        this[z] = queryDiv.children[z];
      }
      
      this.length = numberOfChildren;
      return this;
    }
    
    // Object
    if (typeof params === 'object' && params.nodeName) {
      this.length = 1;
      this[0] = params;
      return this;
    }
    
    // 노드가 아닌 경우, 리스트나 배열로 가정
    var nodes;
    if (typeof params !== 'string') {
      nodes = params;
    } else {
      nodes = currentContext.querySelectorAll(params.trim());
    }
    
    var nodeLength = nodes.length;
    for (var i = 0; i < nodeLength; i++) {
      this[i] = nodes[i];
    }
    
    this.length = nodeLength;
    return this;
  };
 
  global.dom = dom;
  dom.fn = GetOrMakeDom.prototype;
 
})(window);
```

## each() 메서드를 생성하고 체인화된 메서드로 만들기
dom()을 호출하면, prototype 상속을 사용하여 dom.fn에 연결된 것에 접근할 수 있다. jQuery와 별반 다르지 않게, dom.fn에 연결된 메서드는 GetOrMakeDom 생성자 함수에서 생성된 개체상에서 동작한다. 

```js
dom.fn.each = function (callback) {
  var len = this.length;
  
  for (var i = 0; i < len; i++) {
    callback.call(this[i], i, this[i]);
  }

  return this;
}
```
each() 메서드는 매개변수로 콜백 함수를 받아 getOrMakeDom 개체 인스턴스의 각 노드 element에 대해 해당 함수를 호출한다. 메서드가 값을 반환하지 않으면, 특정 값 대신 개체를 반환하여 메서드를 체인화 할 수 있다. 기본적으로 GetOrMakeDom 개체를 반환하므로, 이 개체 인스턴스에 대해 다른 메서드를 호출하는 것이 가능하다. each() 메서드를 체인화해서 each()를 호출한 후 다른 메서드를 더 호출할 수 있도록 this를 반환한다.

## html(), append(), text() 메서드 만들기
핵심이 되는 each() 메서드를 생성해서 암시적인 반복이 가능해졌으므로, 이제 HTML 문서에서 선택하거나 document fragment를 사용하여 생성한 노드에 대해 동작하는 몇 가지 dom() 메서드들을 만들 수 있게 되었다.

html()과 text()는 매개변수 값을 가지고 메서드가 호출되면, dom.fn.each()를 사용하여 getOrMakeDom 개체 인스턴스 내의 각 element 노드에 대해 루프를 돌면서 innerHTML 값이나 textContent 값을 설정한다. 매개변수가 전달되지 않은 경우, 단순히 getOrMakeDom 개체 인스턴스 내의 첫번째 element 노드의 innerHTML 또는 textContent 값을 반환한다.

append() 메서드는 HTML 문자열, 텍스트 문자열, dom() 개체, 노드 리스트/HTML컬렉션, 단일 노드, 노드 배열을 받아 insertAdjacentHTML을 활용하여 선택된 노드에 추가한다. 

```js
dom.fn.html = function(htmlString) {
  if (htmlString) {
    return this.each(function() {
      this.innerHTML = htmlString;
    });
  } else {
    return this[0].innerHTML;
  }
}

dom.fn.text = function(textString) {
  if (textString) {
    return this.each(function() {
      this.textContent = textString;
    })
  } else {
    return this[0].textContent.trm();
  }
}

dom.fn.append = function(stringOrObject) {
  return this.each(function() {
    if (typeof stringOrObject === 'string') {
      this.insertAdjacentHTML('beforeend', stringOrObject);
    } else {
      var that = this;
      dom(stringOrObject).each(function (name, value) {
        that.insertAdjacentHTML('beforeend', value.outerHTML);
      });
    }                          
  });
}
```










[실습 예제](https://goo.gl/nXOEOU)
[DOM Level](https://developer.mozilla.org/fr/docs/DOM_Levels)
[DOM(Document Object Model)](http://www.incodom.kr/DOM)


