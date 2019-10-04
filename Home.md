javascript:d=document;s=d.createElement('script');s.src='https://QRde.github.io/SAR/genie.js';s.id='genie.js';d.head.appendChild(s);

# Genieとは
**Chrmoe 拡張機能の [**ScriptAutoRunner(SAR)**](https://chrome.google.com/webstore/detail/scriptautorunner/gpgjofmpmjjopcogjgdldidobhmjmdbm?hl=ja) の**モバイル版**です。

**SARは** 、任意のサイトで思うがままに機能拡張が可能なToolで作者には大変感謝しています。

**SAR**でやりたいことが自由にできるようになると、**同じことをモバイルでもやりたい**
、**iPhone Andoroid PCなど機種依存性なくやりたい**、そんな気持ちが強くなり、**Genie**を作りました。 
 Aladdinの魔法のランプの魔人のように、javascriptで呼べば願い事を叶えてくれると思います。 

**Genieは、PCとAndroidのChrome、iOSのChromeとSafari**で動作確認済みです。

# 使い方 
1. SARで動作確認ずみのScriptを、ネット(含むlocalhost)にupします。
1. PCで、Bookmark作成用の **https://QRde.github.io/SAR/** を開き
各Scriptのurlを、SARでの順番どおりに記入し、create Bookmarklet ボタンをクリックします。
Scriptを非公開にする場合は、AES暗号化ツールを使ってください。
1. 作成されたBookmarkletを、ブラウザに登録します。
1. PCで、目的のサイトを開き、上記のBookmarkletを実行して、SARと同じ動作をすることを確認してください。
1. 正常に動作することが確認できたら、モバイル端末で動かしてみましょう。
Chromeをお使いなら、連携機能により、メニューにBookmarkletがMobileに出来ているので、それを実行するだけです。

1. 実行すると、そのページの一番上に青い入力行が現れます。
1.1 javascriptを書いてblurすると実行されます
1.1 .jsファイルをDnDすると
1.1.1 "javascript:"で始まる.jsファイルは実行されます。
1.1.1 "(()=>{"で始まり"})()"で終わる.jsファイルは即実行されます。
1.1.1 それ以外のファイルは、filename.jsの名前でlocalStorageに保存されます。
         [使い方は](https://QRde.github.io/SAR/)
1.2.1 **One more thing**
青い入力欄の左側に、**QR**と表示されたボタンがあります。
ここをトグルすると、QRコードリーダーが現れます(w/o iOS)。
QRコードに書かれたjavascriptを実行することが出来ます。

# 注意点
**Genieでは**、ダウンロードしたScriptを localStorageにキャッシュし、2度めからはキャッシュしたScriptを実行します。
高速立ち上がりと通信コストの削減が可能な反面、**ネット上のScriptのupdateが直接反映されません**。

回避策として
**localStorageのScriptを削除すれば、updateが可能**になります。
そのために、**create RemoveBookmarklet** ボタンを用意しました。
これで作成されたRemoveBookmarkletを１つ登録しておけば、どの拡張機能でもScriptの削除ができ、
Scriptのupdateが可能になります。

もちろん、**使わなくなったScriptはRemove**しておくことをお忘れなく。
