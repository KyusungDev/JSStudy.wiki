# 디자인 패턴 실용 - 프락시 패턴
하나의 객체가 프락시(대리자) 역할을 수행하여 상황에 따른 다른 객체에 접근하게 해주거나 다른 함수를 호출하게 해주는 패턴이다.

### 활용
대표적인 예로 서버와 클라이언트 사이에 중간자 역할로 자주 사용된다. 클라이언트가 서버에 직접 접근하지 못하도록, 한 단계 가상화 또는 캡슐화하는 기능이다. 이로써 서버의 기능들이 클라이언트에 직접 노출되지 않게한다.   
클라이언트와 서버 사이에 적용하면 요청에 흐름을 제어할수 있어서 서버에 과부하를 줄일 수 있다.

### 예제
```js
// 프락시 패턴과 캐시 기능 구현
<html>
<body>
    <video style="width:240px" id="videoBunnySmall" src="http://media.w3.org/2010/05/bunny/movie.ogv"></video>
    <video style="width:320px" id="videoBunnyMedium" src="http://media.w3.org/2010/05/bunny/movie.ogv"></video>
    <video style="width:480px" id="videoBunnyLarge" src="http://media.w3.org/2010/05/bunny/movie.ogv"></video>

    <div id="controlPanel">
        <select id="controlVideo">
            <option>videoBunnySmall</option>
            <option>videoBunnyMedium</option>
            <option>videoBunnyLarge</option>
        </select>
        <button id="play">Play</button>
        <button id="pause">Pause</button>
        <button id="volumeUp">Volume+</button>
        <button id="volumeDown">Volume-</button>
    </div>
    <script>
    (function () {
        var divControlPanel = document.getElementById("controlPanel"),
            selectControlVideo = document.getElementById("controlVideo"),
            controlVideo = {
                "play": function (video) {
                    video.play();
                },
                "pause": function (video) {
                    video.pause();
                },
                "volumeUp": function (video) {
                    if (video.volume <= 0.9) {
                        video.volume += 0.1;
                    } else {
                        video.volume = 1;
                    }
                },
                "volumeDown": function (video) {
                    if (video.volume >= 0.1) {
                        video.volume -= 0.1;
                    } else {
                        video.volume = 0;
                    }
                },
                "getVideoById": function (id) {
                    return document.getElementById(id);
                }
            },
            proxyClickEventHandler = (function () {
                var cache = {};
                return function (command) {
                    var video;
                    if (controlVideo.hasOwnProperty(command)) {
                        if (cache.hasOwnProperty(selectControlVideo.value)) {
                            video = cache[selectControlVideo.value];
                        } else {
                            video = controlVideo.getVideoById(selectControlVideo.value);
                            cache[selectControlVideo.value] = video;
                        }
                        controlVideo[command].call(this, video);
                    }
                };
            }());


        divControlPanel.addEventListener("click", function (e) {
            var target = e.target || e.srcElement;
            proxyClickEventHandler(target.id);
        }, true);
    }());

    </script>
    </body>
</html>
```
[Example](https://goo.gl/X2K8Iq)


```js
// 프락시 패턴을 이용한 비동기 요청/응답 처리 이슈 해소
<html>
<head>
    <style>
    #chatLog {
        border:1px solid black;
        width: 200px;
        height: 200px;
        overflow-y: scroll;
    }
    </style>
</head>
<body>
    <div id="chatLog"></div>
    <form id="formChat">
        <input type="text" id="inputChat"></input>
        <input type="submit" value="send"></input>
    </form>
    <script>
    (function () {
        var divChatLog = document.getElementById("chatLog"),
            formChat = document.getElementById("formChat"),
            inputChat = document.getElementById("inputChat"),
            isPending = false,
            requestChat = [];

        formChat.addEventListener("submit", function () {
            proxySendChat(inputChat.value);
            inputChat.value = "";
            event.returnValue = false;
            return false;
        });

        function proxySendChat(chat) {
            if (isPending === true) {
                requestChat.push(chat);
            } else {
                sendChatRequest([chat]);
            }
        }
        function sendChatRequest(chats) {
            var xhr = new XMLHttpRequest();
            xhr.open("POST", "./send_chat.php", true);
            xhr.setRequestHeader("Content-type", "application/x-www-form-urlencoded");
            isPending = true;
            xhr.onload = function () {
                var pChat = document.createElement("p");
                pChat.innerHTML = xhr.responseText;
                divChatLog.appendChild(pChat);
                if (requestChat.length > 0) {
                    sendChatRequest(requestChat);
                    requestChat = [];
                } else {
                    isPending = false;
                }
            };
            xhr.send("chats=" + encodeURIComponent(JSON.stringify(chats)));
        }

    }());
    </script>
</body>
</html>
```
[Example](https://goo.gl/ZOZ7V3)

### 프락시를 활용한 래퍼 기능 구현
자바스크립트는 유동적으로 변수, 함수에 대하여 쉽게 접근하고 호출할 수 있다. 따라서 기존에 있는 함수를 다른 함수로 감싸는 래퍼(wrapper) 형식의 기능을 쉽게 제공할 수 있다. 이는 다른 라이브러리나 모듈의 함수를 사용하기 전에 전처리를 편하게 할 수 있음을 의미한다.

```js
// 프락시 패턴을 이용한 래퍼 구현
function wrap(func, wrapper) {
  return function() {
    var args = [func].concat(Array.prototype.slice.call(arguments));
    return wrapper.apply(this, args);
  };
}
function existingFunction() {
  console.log("Existing function is called with arguments");
  console.log(arguments);
}

var wrappedFunction = wrap(existingFunction, function (func) {
  console.log("Wrapper function is called with arguments");
  console.log(arguments);
  func.apply(this, Array.prototype.slice.call(arguments, 1));
});

console.log("1. Calling existing function");
existingFunction("First argument", "Second argument", "Third argument");

console.log("\n2. Calling wrapped function");
wrappedFunction("First argument", "Second argument", "Third argument");
```
[Example](https://goo.gl/RGdn9M)

```js
// 기존 함수를 백업하여 활용하는 래퍼 예
(function () {
    function wrap(func, wrapper) {
        return function() {
            var args = [func].concat(Array.prototype.slice.call(arguments));
            return wrapper.apply(this, args);
        };
    }
    var _existingFunction = existingFunction,
        existingFunction = wrap(_existingFunction, function (func) {
            console.log("Wrapper function is called with arguments");
            console.log(arguments);
            func.apply(this, Array.prototype.slice.call(arguments, 1));
        });

    function existingFunction() {
        console.log("Existing function is called with arguments");
        console.log(arguments);
    }

    // 변수 접근 우선순위에 따라 변수에 먼저 접근하게 된다
    console.log("1. Calling wrapped existing function");
    existingFunction("First argument", "Second argument", "Third argument");
}());
```

### 래퍼를 활용한 로그 기록 구현
모듈이나 객체에 속성으로 있는 함수를 호출하게 될 때는 수작업이 아니라 자동으로 전체 함수에 대한 래퍼함수를 설정할 수 있다. 함수를 객체로 관리하는 경우에 일괄적으로 프락시 패턴을 적용해서 추가적인 전처리 로직을 삽입하게 되면 디버깅이나 사용자의 행동 패턴 분석, 또는 라이브러리의 활용도를 통계적으로 분석하는 용도로 활용할 수 있다.

```js
// 로그 기록을 위한 래퍼 예
(function () {
  var car = {
    beep: function beep() {
      alert("BEEP");
    },
    brake: function brake() {
      alert("STOP!");
    },
    accelerator: function accelerator() {
      alert("GO"); }
  };

  function wrap(func, wrapper) {
    return function() {
      var args = [func].concat(Array.prototype.slice.call(arguments));
      return wrapper.apply(this, args);
    };
  }
  function wrapObject(obj, wrapper) {
    var prop;
    for (prop in obj) {
      if (obj.hasOwnProperty(prop) && typeof obj[prop] === "function") {
        obj[prop] = wrap(obj[prop], wrapper);
      }
    }
  }

  wrapObject(car, function (func) {
    console.log(func.name + " has been invoked");
    func.apply(this, Array.prototype.slice(arguments, 1));
  });

  car.accelerator();
  car.beep();
  car.brake();
}());
```
[Example](https://goo.gl/200a2f)