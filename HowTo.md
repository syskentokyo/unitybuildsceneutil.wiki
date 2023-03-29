# 更新・対象バージョン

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




## ビルドの仕方


<img width="344" alt="ビルド開始ボタン" src="https://user-images.githubusercontent.com/6370321/228331544-11eabfe8-d3b4-4912-b096-1a8742ffa9d8.png">

UnityのFileメニューの下にあります。
Build***でそれぞれ設定ファイルを使い、ビルドを行います。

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


