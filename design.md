libproxydynlang
===============

## アクティビティ図 ##
### 基本機能  ###
![class design](https://github.com/siranovel/libproxydynlang/blob/master/images/actProxyDynLang.jpg)  

### Thread  ###
|アクティビティ図|ステートチャート図|
|---|---|
|![class design](https://github.com/siranovel/libproxydynlang/blob/master/images/actProxyDynLangThread.jpg)|![class design](https://github.com/siranovel/libproxydynlang/blob/master/images/stmProxyDynLangThread.jpg)|

## クラス図 ##
![class design](https://github.com/siranovel/libproxydynlang/blob/master/images/pkgLibProxyDynLang.jpg)

## シーケンス図 ##

* 動的言語の初期化シーケンス  
![sd init](https://github.com/siranovel/libproxydynlang/blob/master/images/sdInit.jpg)

* 動的プログラムの解析  
![sd parse](https://github.com/siranovel/libproxydynlang/blob/master/images/sdParse.jpg)

* 各動的ファイル内の関数を実行  
![sd funcall](https://github.com/siranovel/libproxydynlang/blob/master/images/sdFuncall.jpg)

* 各動的ファイル内のスタティックメゾットを実行  
![sd staticMethod](https://github.com/siranovel/libproxydynlang/blob/master/images/sdStaticMethodCall.jpg)

* 各動的ファイル内のクラスのインスタンス生成  
![sd instanse](https://github.com/siranovel/libproxydynlang/blob/master/images/sdInstance.jpg)

* 各動的ファイル内のオブジェクトメソットを実行  
![sd objectMethodCall](https://github.com/siranovel/libproxydynlang/blob/master/images/sdObjectMethodCall.jpg)

* 各動的言語の終了処理  
![sd end](https://github.com/siranovel/libproxydynlang/blob/master/images/sdEnd.jpg)

* パラメータ設定  
![sd set param](https://github.com/siranovel/libproxydynlang/blob/master/images/sdSetParam.jpg)

* 戻り値取得  
![sd getReturn](https://github.com/siranovel/libproxydynlang/blob/master/images/sdGetReturn.jpg)
