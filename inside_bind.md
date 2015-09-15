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