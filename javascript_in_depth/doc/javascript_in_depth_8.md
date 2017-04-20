# 디자인 패턴 실용 - 데커레이터 패턴
호출 대상이 되는 객체에 추가 기능들을 자유롭게 추가하는 패턴이다.

### 활용
데커레이터 패턴을 유용하게 이용할 수 있는 곳은 바로 검증 도구이다. 데커레이터 패턴을 이용해 검증 도구를 모듈화해서 사용하면 입력 양식이 여러 종류가 있는 페이지에서는 공통 모듈로 사용할 수 있으며 손쉽게 확장이 가능하다.

### 특징
데커레이터 패턴의 장점은 한 번 체계를 만들어두면 허용되는 범위 안에서는 확장하고 으용하는 것이 매우 편리하다는 점이다. 하지만 반대로 첫 번째 체계를 만드는 것이 어려울 수도 있고, 허용 가능한 범위를 결정하고 난 다음, 특정한 상황에 따라 조금 다르게 처리하고 싶을 때 소스를 따라가면서 수정하는 것이 다소 어려울 수도 있다. 그럼에도 자바스크립트를 이용하여 객체지향 프로그래밍을 할 때 매우 유용하게 사용할 수 있는 디자인 패턴이다.

### 예제
```js
// 폼 검증을 위한 데커레이터 패턴 실용

<html>
<body>
    <form id="personalInformation">
        <label>First name: <input type="text" class="validate" data-validate-rules="required alphabet" name="firstName"></input></label><br/>
        <label>Last name: <input type="text" class="validate" data-validate-rules="required alphabet" name="lastName"></input></label><br/>
        <label>Age: <input type="text" class="validate" data-validate-rules="number" name="age"></input></label><br/>
        <label>Gender: <select class="validate" data-validate-rules="required">
            <option>Male</option>
            <option>Female</option>
        </select></label><br/>
        <input type="submit"></input>
    </form>

    <script>
    (function () {
        var formPersonalInformation = document.getElementById("personalInformation"),
            validator = new Validator(formPersonalInformation);

        function Validator (form) {
            this.validatingForm = form;
            form.addEventListener("submit", function () {
                if (!validator.validate(this)) {
                    event.preventDefault();
                    event.returnValue = false;
                    return false;
                }
                alert("Success to validate"); 
                return true;
            });
        }

        Validator.prototype.ruleSet = {};
        Validator.prototype.decorate = function (ruleName, ruleFunction) {
            this.ruleSet[ruleName] = ruleFunction;
        }
        Validator.prototype.validate = function (form) {
            var validatingForm = form || this.validatingForm,
                inputs = validatingForm.getElementsByClassName("validate"),
                length = inputs.length,
                i, j,
                input,
                checkRules, rule, ruleLength;

            for(i = 0 ; i < length ; i++) {
                input = inputs[i];
                if (input.dataset.validateRules) {
                    checkRules = input.dataset.validateRules.split(" ");
                    ruleLength = checkRules.length;
                    for (j = 0 ; j < ruleLength ; j++) {
                        rule = checkRules[j];
                        if (this.ruleSet.hasOwnProperty(rule)) {
                            if (!this.ruleSet[rule].call(null, input)) {
                                return false;
                            }
                        }
                    }
                }
            }
        };

        validator.decorate("required", function (input) {
            if (!input.value) {
                alert(input.name + " is required");
                return false;
            }
            return true;
        });

        validator.decorate("alphabet", function (input) {
            var regex = /^[a-zA-Z\s]*$/;
            if (!regex.test(input.value)) {
                alert(input.name + " has to be only alphabets");
                return false;
            }
            return true;
        });

        validator.decorate("number", function (input) {
            var regex = /^[0-9]*$/;
            if (!regex.test(input.value)) {
                alert(input.name + " has to be only numbers");
                return false;
            }
            return true;
        });
    }());
    </script>
</body>
</html>
```
[Example](https://goo.gl/kukv7W)

### 객체 기반 데커레이터 패턴
데커레이터 패턴은 검증 도구 외에도 객체지향 개념을 자바스크립트에 적용하려고 할 때 이용할 수 있다. 즉, 하나의 객체에 여러 가지 기능들을 추가함으로써 기존의 객체에 추가로 꾸며진 객체를 만들어 낼 수 있다. 다음은 다양한 컴퓨터를 데커레이터 패턴을 이용해서 다르게 생성하고 다른 부품을 컴퓨터에 추가하여 가격을 알아보는 예이다.

```js
// 객체기반 데커레이터 패턴
(function () {
    function Computer(name) {
        this.name = name;
        this.price = 0;
        this.parts = [];
    }

    Computer.prototype = {
        showPrice: function () {
            console.log(this.name + " costs $" + this.price);
        },
        showParts: function () {
            var partString = "- Parts information\n",
                length = this.parts.length,
                i;

            for (i = 0 ; i < length ; i++) {
                partString += this.parts[i].name + ": $" + this.parts[i].price + "\n";
            }
            console.log(partString + "\n- Total: $" + this.price);
        },
        decorate: function (part) {
            this.price += part.price;
            this.parts.push(part);
        }
    };

    function ComputerDecorator() {
        this.decorateParts = {};
    }
    ComputerDecorator.prototype.decorateComputer = function (computer, partName) {
        if (this.decorateParts.hasOwnProperty(partName)) {
            computer.decorate(this.decorateParts[partName]);
            console.log("Decorating " + computer.name + " with " + partName);
        }
        return computer;
    };
    ComputerDecorator.prototype.addDecoratePart = function (partName, price) {
        this.decorateParts[partName] = {
            name: partName,
            price: price
        };
    };

    var computerDecorator = new ComputerDecorator();
    computerDecorator.addDecoratePart("CPU", 200);
    computerDecorator.addDecoratePart("8GB memory", 100);
    computerDecorator.addDecoratePart("4GB memory", 50);

    console.log("1. Home computer");
    var homeComputer = new Computer("Home computer");
    homeComputer = computerDecorator.decorateComputer(homeComputer, "CPU");
    homeComputer = computerDecorator.decorateComputer(homeComputer, "4GB memory");
    homeComputer.showPrice();
    homeComputer.showParts();

    console.log("\n2. Work computer");
    var workComputer = new Computer("Work computer");
    workComputer = computerDecorator.decorateComputer(workComputer, "CPU");
    workComputer = computerDecorator.decorateComputer(workComputer, "8GB memory");
    homeComputer.showPrice();
    workComputer.showParts();
}());
```
[Example](https://goo.gl/jwmmSV)

### 함수 기반 데커레이터 패턴
함수에도 추가 기능을 수행하기 위해 데커레이터 패턴을 적용하기도 한다. 프락시 패턴의 래퍼 기능을 데커레이터 패턴과 함께 사용하면, 해당 함수가 호출되기 전에 여러 가지 함수가 호출될 수 있도록 응용할 수 있다. 

```js
// 모니터링 기능을 위한 데커레이터 패턴과 프락시 패턴의 조합
(function () {
    var monitorTool,
        car,
        wrapperFunction;

    monitorTool = (function () {
        var functionSequence = [];
        return {
            decorate: function (name, func) {
                functionSequence.push({
                    name: name,
                    func: func });
            },
            monitor: function (func) {
                var length = functionSequence.length;
                for (i = 0 ; i < length ; i++) {
                    functionSequence[i].func.apply(this, arguments);
                }
            }
        };
    }());

    monitorTool.decorate("before", function (func) {
        console.log(func.name + " function has started at " + Date.now());
    });
    monitorTool.decorate("decorated", function (func) {
        func.apply(this, Array.prototype.slice(arguments, 1));
    });
    monitorTool.decorate("after", function (func) {
        console.log(func.name + " function has finished at " + Date.now());
    });

    wrapperFunction = monitorTool.monitor;

    car = {
        beep: function beep() {
            alert("BEEP"); },
        brake: function brake() {
            alert("STOP!");
        },
        accelerator: function accelerator() {
            alert("GO");
        }
    };

    function wrap(func, wrapper) {
        return function() {
            var args = [func].concat(Array.prototype.slice.call(arguments));
            return wrapper.apply(this, args);
        };
    }

    function wrapObject(obj, wrapper) {
        var prop;
        for(prop in obj) {
            if (obj.hasOwnProperty(prop) && typeof obj[prop] === "function") {
                obj[prop] = wrap(obj[prop], wrapper);
            }
        }
    }


    wrapObject(car, wrapperFunction);

    console.log("A. car.accelerator() monitor");
    car.accelerator();

    console.log("\nB. car.beep() monitor");
    car.beep();

    console.log("\nC. car.brake() monitor");
    car.brake();

}());
```
[Example](https://goo.gl/bLj4Iu)