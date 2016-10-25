FlashReady.js は、Flashが実際に利用可能かどうかを判別する簡単な方法を提供します。

判別は 1kb の [FlashReady.swf](https://github.com/uupaa/FlashReady.js/tree/master/as3/FlashReady/bin) を実際に読み込む事で行います。

```js
window.onload = function() {
  var flash = new FlashReady({
    swf: "as3/FlashReady/bin/FlashReady.swf",
    callback: function(ready) { // @arg Boolean - flash.ready と同じ値が格納されています
      console.log("flash.ready", flash.ready);
      alert(ready);
    }
  });
}
```

## flash.ready が true になる条件

以下の条件を全て満たすと flash.ready は true になります。

- Flash がインストールされている
- FlashReady.swf のパスが正しい
- FlashReady.swf の読み込みが速やかに行われた(タイムアウトしなかった)
- ブラウザに FlashReady.swf の実行がブロックされなかった

## flash.ready が false になるパターン

以下の何れかの条件に該当すると flash.ready は false になります。

- Flash がインストールされていない
- FlashReady.swf のパスが間違っている
- FlashReady.swf の読み込みに時間がかかってしまいタイムアウトした
- ブラウザが FlashReady.swf の実行を完全にブロックした
- ブラウザが FlashReady.swf の実行をブロックし、選択肢 **実行しますか? (はい)|(いいえ)** を表示しているタイミングでそのままタイムアウトした
- ブラウザが FlashReady.swf の実行をブロックし、選択肢 **実行しますか? (はい)|(いいえ)** でユーザが **いいえ** を選択した

