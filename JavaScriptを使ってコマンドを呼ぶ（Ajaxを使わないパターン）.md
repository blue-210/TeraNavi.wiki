# JSとコマンドを連携させる

Ajaxを使わない場合（画面遷移をさせる場合）は以下のやり方がもっとも基本的な形になると思います。
コンテキストからの絶対パスで指定するのは、FrontServletを通してページ遷移してもちゃんと動くようにするためです。

HTML

`<a href="/TeraNavi/front/command.propertiesに登録したコマンド名"></a>`

またはformがあって

`<form action="/TeraNavi/front/command.propertiesに登録したコマンド名">`
`<input type="submit">`
`</form>`


といった形です。これらはJSを使わなくても良いパターン。ただし、Ajaxを使っていないため画面遷移が発生します。

次はbuttonを使って、Ajaxでコマンドと連携させるパターンを見てみます。
好きなid名をつけて、それをJSで取得して・・・といった流れになります。

ボタンがクリックされたときに発動させる。
HTML
`<button id="send"></button>`

`JS`
<script src="https://gist.github.com/blue-210/9902fade98a2d4edac65.js"></script>