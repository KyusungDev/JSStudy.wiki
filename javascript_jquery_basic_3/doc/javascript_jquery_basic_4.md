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

http://hellowk1.blogspot.kr/2015/07/jquery-fnextend-vs-extend.html
http://codefactory.kr/2011/12/07/jquery-performance-tips-and-tricks/
http://blog.bigbinary.com/2010/02/15/how-jquery-selects-elements-using-sizzle.html
http://blog.naver.com/PostView.nhn?blogId=jjoommnn&logNo=130145313318&parentCategoryNo=&categoryNo=&viewDate=&isShowPopularPosts=false&from=postView
[예제](https://goo.gl/J2wqSW)

Sizzle.js

$("p").redColor() 의 동작

// 89
var jQuery = function( selector, context ) {
    return new jQuery.fn.init( selector, context );
},

// 2960
jQuery.fn.init = function( selector, context, root ) {
    return ( context || root ).find( selector );
}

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