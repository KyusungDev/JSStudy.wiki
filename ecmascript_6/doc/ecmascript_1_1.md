## ECMAScript
### Ecma 인터내셔널
Ecma 인터내셔널은 정보와 통신 시스템을 위한 국제적이면서도 회원국 기반의 비영리 표준화 기구이다. 이 이름은 이 기구의 국제적 확장을 반영하여 1994년에 European Computer Manufacturers Association (ECMA)에서 바뀐 것이다. 그 결과 이 이름은 더 이상 두문자어가 아니며 더 이상 대문자만을 사용하지 않는다.  
  
이 기구는 원래 1961년에 유럽에서 컴퓨터 시스템을 표준화하기 위해 세워졌다. 멤버십은 유럽에서 컴퓨터나 통신 시스템을 생산하고 시장화하고 개발하는 회사들에게 열려 있다. 이 기구는 제네바에 위치해 있다.

참조 : [Ecma 인터내셔널](https://goo.gl/8Jbi3X)

### ECMAScript
Ecma 인터내셔널의 ECMA-262 기술 규격에 정의된 표준화된 스크립트 프로그래밍 언어이다.   
  
1996년 3월, 넷스케이프사에서 출시한 넷스케이프 네비게이터 2.0을 출시하면서 자바스크립트를 지원하기 시작하였다. 웹 페이지 동작을 향상시키는 언어로서 자바스크립트의 성공은 마이크로소프트가 적당히 호환되는 J스크립트를 개발하는 계기가 되었다. J스크립트는 1996년 8월, IE 3.0에 포함되어 출시되었다.
넷스케이프는 표준화를 위해 자바스크립트 기술 규격을 ECMA 인터내셔널에 제출하였고, 이 규격에 대한 작업은 ECMA-262의 이름으로 1996년 11월부터 시작됐다. ECMA-262는 ECMA Technical Committee 39(TC39)에서 유지 및 개선한다.
  
자바스크립트와 J스크립트는 모두 ECMA스크립트와의 호환을 목표로 하면서, ECMA 규격에 포함되지 않는 확장 기능을 제공한다.

참조 : [ECMA-262](http://www.ecma-international.org/ecma-262/6.0/ECMA-262.pdf)

**ECMA-262**  
ECMA 인터내셔널의 기술 규격서  
현재 ECMAScript 2017(ES8)까지 발표되었다.  

참조 : [Standard ECMA-262](https://www.ecma-international.org/publications/standards/Ecma-262-arch.htm)

### ECMAScript 버전
![ecmascript_1_1_history](https://github.com/KyusungDev/JSStudy/wiki/ecmascript_6/images/ecmascript_1_1_history.png)

### ECMAScript 버전별 브라우저 지원현황
- [ES5](http://kangax.github.io/compat-table/es5/)
- [ES6](http://kangax.github.io/compat-table/es6/)
- [2016+](http://kangax.github.io/compat-table/es2016plus/)


### 요약
- ECMAScript는 JavaScript 프로그래밍 언어를 정의하는 국제 표준의 이름
- Ecma International 국제 표준화 기구의 Technical Committee 39(TC39)에서 논의
- ECMA-262 및 ISO/IEC 16262로 발행

브라우저가 자바스크립트를 실행하기 위해서는 자바스크립트 엔진을 개발해야 하는데, 이때 필요한 개발 명세서가 ECMA-262이다.

**자바스크립트 역사**  
- 1995년 5월 넷스케이프의 Brendan Eich가 열흘만에 만듬 "모카"
- 1995년 9월 넷스케이프 네비게이터 2.0 베타에 탑재 "라이브 스크립트"
- 1995년 12월 넷스케이프 2.0b3 탑재 "자바스크립트"
- 1996년 8월 마이크로소프트에서 복제해서 IE 3에 탑재 "JScript"
- 1996년 ~ 1997년 ECMA에 표준화 요청, ECMA-262 1판에서 표준화 "ECMAScript", "ES1"
- 1999년 ES3 
- 2000년 ES4, 첫번째 시도
- 2003년 ~ 2004년 E4X, ECMAScript를 위한 XML 확장
- 2005년 ~ 2007년 ES4, 두번째 시도
- 2008년 ES4 버려짐 (폐기)
- 2009년 ES5
- 2011년 ES5.1
- 2015년 6월 ES6(ES2015) 대규모 수정, ES6부터 TC39는 매년 ECMAScript 표준을 업데이트하기로 결정함
- 2016년 6월 ES7(ES2016) 발표
- 2017년 7월 ES8(ES2017) 발표
- 현재. ES9(ES2018) 논의 중 [TC39 github](https://github.com/tc39/proposals)

**참조**  
- [ECMAScript 6의 새로운 것들!](https://www.slideshare.net/WooyoungCho/ecmascript-6-64456124)
- [JavaScript Versions](https://www.w3schools.com/js/js_versions.asp)
- [ES2016(ES7)의 변화](https://www.zerocho.com/category/EcmaScript/post/57d51fd976f9ec00153633b5)
- [ES2017(ES8)의 변화 1/2](https://www.zerocho.com/category/EcmaScript/post/58cea165ab6eaa00180c5234)
- [ES2017(ES8)의 변화 2/2](https://www.zerocho.com/category/EcmaScript/post/58d142d8e6cda10018195f5a)
- [ES8 New Features](https://hackernoon.com/es8-was-released-and-here-are-its-main-new-features-ee9c394adf66)

## 스코프
- [스코프와 클로저 정리 내용](https://github.com/KyusungDev/JSStudy/wiki/javascript_in_depth_1)

## 스코프 체인 문제
- [var 문제점](https://goo.gl/nATcCX)
- [해결 방법](https://goo.gl/aAgGKo)
- [let 해결](https://goo.gl/K8q1Ba)

## 호이스팅
- [호이스팅 정리내용](https://github.com/KyusungDev/JSStudy/wiki/javascript_core#%ED%98%B8%EC%9D%B4%EC%8A%A4%ED%8C%85hoisting)

참조: [6.1 ECMAScript6 - let, const](http://poiemaweb.com/es6-block-scope)