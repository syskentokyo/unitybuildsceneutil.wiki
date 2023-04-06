# 更新・対象バージョン

ver2.0.0

# 使い方

## 導入

<img width="449" alt="サブメニュー" src="https://user-images.githubusercontent.com/6370321/228617756-77dbfaf1-2943-4f79-a768-31e5563e2d78.png">


1. UnityPackageインポート
2. SyskenTLib > CustomBuild > AutoCreatePrivateConfigを押してください。個人設定ファイルを作成します


## 設定ファイルの保存先
<img width="493" alt="個人用設定ファイル" src="https://user-images.githubusercontent.com/6370321/228618268-cda54704-b874-4bc2-876f-c9109220bfaf.png">
<img width="493" alt="共通設定ファイル" src="https://user-images.githubusercontent.com/6370321/228618274-c6ab4299-cc51-4c54-ab93-231cede156f6.png">

* プロジェクト共有する設定ファイル
  * 設置場所は、Assets > SyskenTlib > BuildSceneUtil > Editor > 0_CommonConfig
    * ReleaseConfigとDebugフォルダに入っているファイルが設定ファイルとなります 

* 各個人用設定ファイル
  * 設置場所は、Assets > SyskenTlib > BuildSceneUtil > Editor > 1_PrivateConfig
    * Private1BuildConfig ~ Private3BuildConfigファイルが設定ファイルとなります
    * このファイルは、Gitのプッシュ対象になっていません。

## 設定ファイル

<img width="729" alt="設定ファイル" src="https://user-images.githubusercontent.com/6370321/228622730-18656b62-2aa2-439c-a922-a34012b94cbb.png">


* プラットフォーム共通設定
  * Unity標準のビルド設定と同じ項目    
    * IsClearBuildCache
    * IsDevelopmentBuild
    * IsConnectWithProfiler
    * IsDeepProfiling
    * IsAllowDebugging
  * SaveDirectoryPreName: 自動作成フォルダの接頭語
  * SaveAppName:アプリケーションファイルとして保存するときのファイル名
  * SaveDirectoryType: ビルド時に自動でフォルダをつくるかの設定
    * Auto Create Date Dir: 日時でフォルダ作成します
    * OverwriteLastDir: 前回のフォルダに上書きします
    * OverwriteSelectDir: ビルドごとにフォルダを選びます


* アプリ内定義
  * アプリ実行中に参照できる定義があるコンフィグを指定します。
  * ビルドじに指定した定義に入れ替えます。
  * アプリ定義ファイルは、Assets > SyskenTlib > AppConfig > ConfigMaster に多数の設定ファイルが入ってます。


* ユーザオリジナル処理
ユーザオリジナル処理をビルド前、ビルド後に挟むことができます。
また、オリジナル処理に渡すパラメータとして文字列or独自設定ファイルを渡せます。


* マクロ定義
Define定義を設定できます。

* シーン
ビルド対象とするシーンを設定します

* プラットフォーム別
  * Windows,Mac,Android,IOS共通項目
    * IsAutoOpenDirecotryAfterBuild: ビルド後に保存したフォルダを開く
    * IsAutoRunAfterBuild: ビルド後に自動実行します。

  * Android
    * Is Overwritten Build App Bundle: AppBudle形式でビルド
    * Is Overwritten AppID: アプリのIDを上書きするか
      * Overwritten AppID: 上書きするアプリのID
    * Is Overwritten Keystore Config: Keystore系の上書きするか
      * Overwritten Keystore Name:
      * Overwritten Keystore Pass: パスワード
      * Overwritten Keystore Key Alias Name:
      * Overwritten Keystore Key Alias Pass: パスワード


  * iOS
    * Is Overwritten App ID And TeamID: アプリID、チームIDを上書きするか
      * Overwritten App ID: 上書きするアプリID
      * Overwritten TeamID: 上書きするチームID


## アプリ内定義ファイルについて

* Assets > SyskenTlib > AppConfig > ConfigMaster にアプリ実行中にアクセスできる設定ファイルが入っています。

 * ReleaseAppConfig
 * Adhoc1AppConfig
 * Adhoc2AppConfig
 * Development1AppConfig
 * Development2AppConfig
 * Development3AppConfig
 * Private1AppConfig
 * Private2AppConfig

* UnityEditorAppConfig
  * これは、ダミーの定義です。

* AppRootConfig
  * これは、設定ファイルをアプリ実行中二参照するときに、設定ファイルへ経由するためのファイルです
  * 編集しないでください

### 使い方

1. AppConfigManager.prefabをシーンに追加します
2. AppConfigManager.instance.GetCurrentConfig().メソッド名で、設定ファイルに書かれた定義を読み取れます

### 編集
* 定義を追加するには、AppConfig.csに変数やメソッドを追加してください。

## ユーザリジナル処理

<img width="483" alt="ユーザオリジナル処理" src="https://user-images.githubusercontent.com/6370321/228627609-079fdee4-2c04-43fe-b012-3b29b1fc10a1.png">

Assets > SyskenTlib > BuildSceneUtil > Editor > UserCustomProcess > UserCustomProcessManager.cs
に、オリジナル処理を記載できます

オリジナル設定ファイルは、右クリックメニューから、BaseuserOriginaConfigで作成できます。
作成後、ビルド設定ファイルのUserOriginalConfigに紐付けてください。



## サブメニュー

<img width="449" alt="サブメニュー" src="https://user-images.githubusercontent.com/6370321/228632712-9e1406ed-85f4-4a8d-ad71-9d2b0f120b80.png">

* OpenLastDiretory: 最後にビルドした先を開く
* LogOutPutLastBuildInfo: 最後にビルドした情報を出力
* FindRootConfig: プロジェクト共通の設定ファイルを束ねるファイルの場所を表示する
* FindRootPrivateConfig: 個人の設定ファイルを束ねるファイルの場所を表示する
* AutoCreatePrivateConfig: 個人用のビルド設定ファイルを作成する
* ReSelectBuildTargetDirectory: ビルド保存先の親フォルダを選び直します。


## ビルドの仕方


<img width="344" alt="ビルド開始ボタン" src="https://user-images.githubusercontent.com/6370321/228331544-11eabfe8-d3b4-4912-b096-1a8742ffa9d8.png">

UnityのFileメニューの下にあります。
Build***でそれぞれ設定ファイルを使い、ビルドを行います。


最初に１度だけ、ビルド結果保存先の親フォルダを決めます
もう１度選ぶのは、サブメニューから行うことができます

* Unityプロジェクト共通
  * BuildRelease
  * BuildAdhoc1
  * BuildAdhoc2
  * BuildDevelopment1
  * BuildDevelopment2
  * BuildDevelopment3

* 各ユーザごと(設定ファイルがgitにプッシュされないため）
  * BuildPrivate1
  * BuildPrivate2
  * BuildPrivate3 


