FlashReady.js は、Flashが実際に利用可能かどうかを判別する簡単な方法を提供します。

```js
window.onload = function() {
  var flash = new FlashReady({
    swf: "as3/FlashReady/bin/FlashReady.swf",
    callback: function(ready) {
      console.log("flash.ready", flash.ready);
      alert(ready);
    }
  });
}
```