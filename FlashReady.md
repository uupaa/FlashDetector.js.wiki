## Namespace

FlashReady.js is located in global.WebModule.FlashReady.
To invoke more easily, [it can also be placed in global.FlashReady](https://github.com/uupaa/WebModule/wiki/WebModule.js#publish-to-global).

> FlashReady.js の名前空間は global.WebModule.FlashReady です。
> より手軽に呼び出せるように、[global.FlashReady に配置することも可能です](https://github.com/uupaa/WebModule/wiki/WebModule.js#publish-to-global)。

## API

- [new FlashReady](#new-flashready) - インスタンスを生成します
- [FlashReady#ready](#flashreadyprototypeready) - Flash が利用可能なら true を返します

## new FlashReady

new FlashReady(**options**) は インスタンスを生成して返します。

**options** に指定可能な値は以下の通りです。

| options      | default value |                    |
|--------------|---------------|--------------------|
| id:String    | "external" + Date.now() | Flash のコンテナとなる Object の ID( `<object id="...">` ) を指定します |
| swf:URLString | "./FlashReady.swf"  | 判別に使用する swf のパスを指定します |
| timeout:Number | 1000               | 判別処理のタイムアウト時間を ms で指定します |
| callback:Function | null            | 判別完了または判別失敗(タイムアウト)でコールバックする関数を指定します |
| container:Node | document.body      | 判別で使用する `<object>` の親Nodeを指定します |

**options.callback** を指定すると、判別完了または判別失敗(タイムアウト)のタイミングで callback(**ready**:Boolean):void の形でコールバックします。**ready** が true なら Flash を利用できます( [FlashReady#ready](#flashreadyprototypeready) と同じ情報です )。

判別は options.swf に指定した 1kb の [FlashReady.swf](https://github.com/uupaa/FlashReady.js/tree/master/as3/FlashReady/bin) を実際に読み込む事で行います。
ブラウザ側でブロックされた場合や、一定時間(options.timeout)が経過した場合は判別失敗となります。


```js
window.onload = function() {
  var flash = new FlashReady({
    timeout: 2000, // 2sec
    swf: "as3/FlashReady/bin/FlashReady.swf",
    callback: function(ready) {
      console.log("flash.ready", flash.ready);
      alert(ready);

    }
  });
}
```

## FlashReady.prototype.ready

FlashReady#ready:Boolean は、Flash が利用可能なら true を返します。
デフォルト値は false です。判別完了前は false を返します。

