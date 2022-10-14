### 1014 harachanがやったこと
* `AlcoholController.php`の`$conversion`, `compact('conversion')`を，`$conversions`, `compact('conversions')`に変更．
    * `$conversions`に入るのはconversions tableのデータすべてが入る気がしたから．
    * さらに，`$conversion = Conversion::first();`を追加
* `Conversion.php`に降順ソート機能を追加
    * output画面に表示するのは一番最後にconversions tableに追加されたデータだから必要そう？
    * メソッド`first`を使えばできそう

色々いじって

* output画面にアルコールの名前まで表示できた．．計算するとこまでは行けませんでした．．
