## setProgressは危険
CustomViewで
```xml
<Linearlayout (省略) orientation="vertical" gravity="bottom">
<TextView/>
</Linearlayout>
```
みたいにして通知領域をいっぱいに広げて、`setProgress`するとプログレスバーが画面外に見切れてしまう  
しかもRelativeLayoutの子の要素のいろんな属性(`scaleX="-1"`とか)が無視されて表示される  
setProgressBarは慎重に使う必要あり
