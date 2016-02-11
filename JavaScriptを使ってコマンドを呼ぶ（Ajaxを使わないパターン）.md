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

$(function(){
    $("#send").on("click",function(){
        $.ajax({
            // urlで飛ばしたいコマンドを指定してあげる
          url: '/TeraNavi/front/コマンド名',
          type:'POST',
        //   Ajaxは基本的にJSONというデータ形式を使うのが一般的。JSONについては後述。
          dataType: 'json',
        //   dataでパラメータ名を指定する。コマンド側でgetParameterのときに使います。
          data:{
            //   キー:バリューで書く。バリューには変数も使えます。
             articleId:id,
             ajax:'true'
          }
       })
    //    成功時の処理
       .done(function(data) {
        /* dataにはコマンドでsetResultしたものがJSON形式で返ってきます。
           たとえば、モーダルを使って「送信しました」と表示させるとか、
           結果を使ってHTML組み立てたりします。
        */
       })
    //    失敗時の処理
       .fail(function() {
        // たとえば、モーダルを使って「送信できませんでした」など。
        // Bootstrapのモーダルはmodal()メソッドを使って表示させられます。
       });
    });
});