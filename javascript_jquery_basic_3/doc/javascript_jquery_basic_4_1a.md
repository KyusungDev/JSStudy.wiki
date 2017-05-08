# `$(selector)`는 어떻게 동작하는가?

### `'$'`변수
```js
// jQuery-3.2.1.js - Code Line 10246
window.jQuery = window.$ = jQuery;
```
**jQuery와 $는 동일한 변수다**   
  
[jQuery 소스 코드 분석 2. 함수 객체 $](http://boycoding.tistory.com/47)

### `jQuery` 변수
```js
// jQuery-3.2.1.js - Code Line 94
var jQuery = function( selector, context ) {
    return new jQuery.fn.init( selector, context );
},
```
`jQuery` 변수는 `jQuery.fn.init` 생성자를 호출하여 새로운 인스턴스를 생성하여 반환하는 [[함수]]로 정의되어 있다. (new를 사용하는 함수이므로 생성자로 부른다)  

[Help understanding jQuery's jQuery.fn.init Why is init in fn
](http://stackoverflow.com/questions/4754560/help-understanding-jquerys-jquery-fn-init-why-is-init-in-fn)

### `jQuery.fn` ? 
`jQuery.fn`은 `jQuery.prototype`의 별칭이다. 이것은 미학적이며 조금만 타이핑을 해도된다.

[What does jQuery.fn mean?](http://stackoverflow.com/questions/4083351/what-does-jquery-fn-mean)  
[Why jQuery do this: jQuery.fn.init.prototype = jQuery.fn?](http://stackoverflow.com/questions/1755080/why-jquery-do-this-jquery-fn-init-prototype-jquery-fn)

### `jQuery.fn.init` 생성자
```js
// jQuery-3.2.1.js - Code Line 2960
init = jQuery.fn.init = function( selector, context, root ) {
	var match, elem;

    // HANDLE: $(""), $(null), $(undefined), $(false)
    if ( !selector ) {
        return this;
    }

    // Handle HTML strings
    if ( typeof selector === "string" ) {
        // ... more code
    }

    // ...
    return jQuery.makeArray( selector, this );
};
```

```js
// jQuery-3.2.1.js - Code Line 3060
init.prototype = jQuery.fn;
```
`jQuery.fn.init` 생성자는 jQuery.prototype 객체와 selector로 전달된 DOM 요소의 검색 결과를 포함하여 반환한다.   
`init` 함수의 `prototype` 객체는 `jQuery.fn` 객체를 가리키도록 설정되어 있다.  

즉, 다음과 같은 구조가 형성된다.  
![javascript_jquery_basic_4_1a_1](https://github.com/KyusungDev/JSStudy/wiki/javascript_jquery_basic_3/images/javascript_jquery_basic_4_1a_1.png)

정리하면, `$("p")`를 실행하면 `jQuery.fn.init` 인스턴스가 생성되며 내부에는 검색된 DOM 요소를 가지게 되고,
`init.prototype`은 `jQuery.fn`를 가리키므로 `jQuery` 객체의 메서드를 사용할 수 있게 된다. (프로토타입 기반의 함수 공유)

> 자바스크립트의 생성 규칙은 모든 객체는 자신을 생성한 생성자 함수의 prototype 프로퍼티가 가리키는 prototype 객체를 자신의 `__proto__` 프로퍼티로 연결한다.
  
```js
// redColor() 동작 과정
(function($) {
  $.fn.redColor = function() {
    // this === jQuery.fn.init 객체
    this.each(function(index) {
      // this === DOM 요소 (p)
      // $(DOM Element) 형태로 다시 검색
      // jQuery-3.2.1.js - Code Line 3041
      // HANDLE: $(DOMElement) {...} 부분에서 해당 DOM 요소포함한 jQuery.fn.init 객체를 반환
      $(this).css("border", "4px solid #f00");
    })
    // 메서드 체인닝 호출을 위해 this 리턴
    return this;
  }
})(jQuery);
```
[redColor() 예제 다시보기](https://goo.gl/1zxwBh)  
  
### jQuery.fn.each() & jQuery.each()
```js
// jQuery.fn.each
// jQuery-3.2.1.js - Code Line 156
each: function( callback ) {
    return jQuery.each( this, callback );
},

// jQuery.each
// jQuery-3.2.1.js - Code Line 356
each: function( obj, callback ) {
    var length, i = 0;

    if ( isArrayLike( obj ) ) {
        length = obj.length;
        for ( ; i < length; i++ ) {
            if ( callback.call( obj[ i ], i, obj[ i ] ) === false ) {
                break;
            }
        }
    } else {
        for ( i in obj ) {
            // obj[i] === this
            if ( callback.call( obj[ i ], i, obj[ i ] ) === false ) {
                break;
            }
        }
    }
    return obj;
},
```
jQuery.fn.each()를 호출하면, this를 매개변수로 jQuery.each()를 호출한다.

[jQuery 소스 코드 분석 5. jQuery.fn.init](http://boycoding.tistory.com/50)  
[jQuery 소스코드 분석과 함께하는 자바스크립트 공부](http://codefactory.kr/2011/12/05/jquery-sourcecode-analysis-javascript-study-2/)


### `jQuery` 확장 vs. `jQuery.fn` 확장
`$("p")`와 같이 선택자를 사용하려고 하는 경우 `jQuery.fn`에 메서드를 추가해야 한다.  
선택자를 사용하는 경우 `jQuery.prototype` 객체를 참조하는 `jQuery.fn.init` 인스턴스가 생성되기 때문에 
`jQuery` 객체에 추가된 메서드는 사용할 수 없다.

- 선택자를 사용하지 않는 경우 jQuery.extend() 사용
- 선택자를 사용하는 경우 jQuery.fn.extend() 사용

```js
jQuery.extend({
    abc: function(){
        alert('abc');
    }
});
// usage: $.abc(). (No selector required like $.ajax().)

jQuery.fn.extend({
    xyz: function(){
        alert('xyz');
    }
});
//usage: $('.selector').xyz(). (Selector required like $('#button').click().)
```




### selector는 어떻게 동작하는가?

jQuery 플러그인은 jQuery 클래스의 fn이란 곳에 플러그인을 만든다.
여기서 fn은 prototype을 줄여 쓴 닉네임일 뿐이다.
jQuery 플러그인은 모두 jQuery의 인스턴스 메서드일 뿐이다.

http://hellowk1.blogspot.kr/2015/07/jquery-fnextend-vs-extend.html
http://codefactory.kr/2011/12/07/jquery-performance-tips-and-tricks/
http://blog.bigbinary.com/2010/02/15/how-jquery-selects-elements-using-sizzle.html
http://blog.naver.com/PostView.nhn?blogId=jjoommnn&logNo=130145313318&parentCategoryNo=&categoryNo=&viewDate=&isShowPopularPosts=false&from=postView
[예제](https://goo.gl/J2wqSW)

Sizzle.js

// 538
var Sizzle = (function( window ) {
    function Sizzle( selector, context, results, seed ) {
        //...
        return result; // Array
    }
    //...
    return Sizzle;
})( window );

// 2795
jQuery.find = Sizzle;

// 2903
jQuery.fn.extend( {
	find: function( selector ) {
    // ...
  }
})

// console.log(jQuery.fn.find)
// console.log($("p").find)
function ( selector ) {
    var i, ret,
      len = this.length,
      self = this;

    if ( typeof selector !== "string" ) {
      return this.pushStack( jQuery( selector ).filter( function() {
        for ( i = 0; i < len; i++ ) {
          if ( jQuery.contains( self[ i ], this ) ) {
            return true;
          }
        }
      } ) );
    }

    ret = this.pushStack( [] );

    for ( i = 0; i < len; i++ ) {
      jQuery.find( selector, self[ i ], ret );
    }

    return len > 1 ? jQuery.uniqueSort( ret ) : ret;
}

// console.log(jQuery.find)
function Sizzle( selector, context, results, seed ) {
  var m, i, elem, nid, match, groups, newSelector,
    newContext = context && context.ownerDocument,

    // nodeType defaults to 9, since context defaults to document
    nodeType = context ? context.nodeType : 9;

  results = results || [];

  // Return early from calls with invalid selector or context
  if ( typeof selector !== "string" || !selector ||
    nodeType !== 1 && nodeType !== 9 && nodeType !== 11 ) {

    return results;
  }

  // Try to shortcut find operations (as opposed to filters) in HTML documents
  if ( !seed ) {

    if ( ( context ? context.ownerDocument || context : preferredDoc ) !== document ) {
      setDocument( context );
    }
    context = context || document;

    if ( documentIsHTML ) {

      // If the selector is sufficiently simple, try using a "get*By*" DOM method
      // (excepting DocumentFragment context, where the methods don't exist)
      if ( nodeType !== 11 && (match = rquickExpr.exec( selector )) ) {

        // ID selector
        if ( (m = match[1]) ) {

          // Document context
          if ( nodeType === 9 ) {
            if ( (elem = context.getElementById( m )) ) {

              // Support: IE, Opera, Webkit
              // TODO: identify versions
              // getElementById can match elements by name instead of ID
              if ( elem.id === m ) {
                results.push( elem );
                return results;
              }
            } else {
              return results;
            }

          // Element context
          } else {

            // Support: IE, Opera, Webkit
            // TODO: identify versions
            // getElementById can match elements by name instead of ID
            if ( newContext && (elem = newContext.getElementById( m )) &&
              contains( context, elem ) &&
              elem.id === m ) {

              results.push( elem );
              return results;
            }
          }

        // Type selector
        } else if ( match[2] ) {
          push.apply( results, context.getElementsByTagName( selector ) );
          return results;

        // Class selector
        } else if ( (m = match[3]) && support.getElementsByClassName &&
          context.getElementsByClassName ) {

          push.apply( results, context.getElementsByClassName( m ) );
          return results;
        }
      }

      // Take advantage of querySelectorAll
      if ( support.qsa &&
        !compilerCache[ selector + " " ] &&
        (!rbuggyQSA || !rbuggyQSA.test( selector )) ) {

        if ( nodeType !== 1 ) {
          newContext = context;
          newSelector = selector;

        // qSA looks outside Element context, which is not what we want
        // Thanks to Andrew Dupont for this workaround technique
        // Support: IE <=8
        // Exclude object elements
        } else if ( context.nodeName.toLowerCase() !== "object" ) {

          // Capture the context ID, setting it first if necessary
          if ( (nid = context.getAttribute( "id" )) ) {
            nid = nid.replace( rcssescape, fcssescape );
          } else {
            context.setAttribute( "id", (nid = expando) );
          }

          // Prefix every selector in the list
          groups = tokenize( selector );
          i = groups.length;
          while ( i-- ) {
            groups[i] = "#" + nid + " " + toSelector( groups[i] );
          }
          newSelector = groups.join( "," );

          // Expand context for sibling selectors
          newContext = rsibling.test( selector ) && testContext( context.parentNode ) ||
            context;
        }

        if ( newSelector ) {
          try {
            push.apply( results,
              newContext.querySelectorAll( newSelector )
            );
            return results;
          } catch ( qsaError ) {
          } finally {
            if ( nid === expando ) {
              context.removeAttribute( "id" );
            }
          }
        }