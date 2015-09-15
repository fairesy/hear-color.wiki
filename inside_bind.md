```js
//mdn bind 구현체
  Function.prototype.bind = function(oThis) {
    if (typeof this !== 'function') { // 직접 호출할 경우을 제외.
      throw new TypeError('Function.prototype.bind - what is trying to be bound is not callable');
    }

    var aArgs   = Array.prototype.slice.call(arguments, 1), // 첫 번째 인자는 this이기 때문에 제외.
        fToBind = this, // 원래 this
        fNOP    = function() {},
        fBound  = function() { 
          return fToBind.apply(this instanceof fNOP //사실 크게 의미 없음
                 ? this
                 : oThis,
                 aArgs.concat(Array.prototype.slice.call(arguments))); //기존 파라메터의 신규 파라메터 추가.
        };

    if (this.prototype) { //[].forEach등은 prototype이 없으나 사실 현재 코드에선 크게 필요 없음
      fNOP.prototype = this.prototype; 
    }
    fBound.prototype = new fNOP();

    return fBound;
  };
```

```js
var aArgs = Array.prototype.slice.call(arguments, 1); 
//key형으로 되어있는 object인 arguments를 배열 형태로 바꾼다. 1은 1번째부터. slice의 start를 지정하기 위한 인자. 0번째는 this니까 제외. 
//slice(start, end) : start는 required. end는 optional. 

var fToBind = this;
var fNOP = function(){}; //noop. 빈 함수.
var fBound = function(){
    var scope = this instanceof fNOP ? this : oThis; //this가 fNOP의 인스턴스이면 this, 아니면 oThis가 새로운 함수의 scope가 된다. 
    var parameter = aArgs.concat(Array.prototype.slice.call(arguments));
    return fToBind.apply(scope, parameter);
};
```

```js
var parameters = {
  length : 4, 
  0 : this,
  1 : "a",
  2 : "b",
  3 : "c"
}
console.log("parameters : " + parameters);

var aArgs = Array.prototype.slice.call(parameters, 1);
console.log("aArgs : " + aArgs);

var parametersToApply = aArgs.concat(Array.prototype.slice.call(parameters));
console.log("toApply : " + parametersToApply);
```
![Imgur](http://i.imgur.com/F0Lawfr.png)