# 注意

このページはJava9版の導入方法を記載しています。

最新版は https://github.com/Morichan/Retuss/wiki/RETUSSの開発環境構築 にありますので、そちらをご覧ください。



# はじめに

RETUSSの開発環境構築の手順について説明します。

概要は、READMEを参照してください。

なお、Windows 10の64bit版を対象としています。



# OpenJDK9 or OpenJDK10のインストール

https://jdk.java.net/ における、OpenJDK9またはOpenJDK10をインストールしてください。

今回は、 https://jdk.java.net/archive/ におけるWindows版のバージョン9.0.4をインストールします。

1. openjdk-9.0.4_windows-x64_bin.tar.gzをダウンロードします。
1. openjdk-9.0.4_windows-x64_bin.tar.gzを解凍します。
   解凍ソフトを使うか、[PowerShellのExpand-Archiveコマンドを利用](https://qiita.com/yasutaka_ono/items/56bb7de669bbfa45fe2b)してください。
1. 解凍したファイル群をまとめたディレクトリを任意の場所に置いてください。
   今回は、 `C:\Program Files\Java\jdk9.0.4\` に配置しました。
1. `C:\Program Files\Java\jdk-9.0.4\bin\` ディレクトリにPathを通してください。
   Pathの通し方は、「コントロールパネル」の「システム」の「システムの詳細設定」における「環境変数」の「システム環境変数」の変数「Path」を利用します。
   分からなければ、「Windows Path 通し方」で調べてください。
1. PowerShellコマンドで `java --version` と打って、それっぽい返事が返ってきたら完了です。



# Gradleのインストール

Gradleをインストールします。
バージョンが古いと動作しないため、バージョン4.2.1以降を参照してください。

詳細は、[Windows10にGradleをインストール](https://qiita.com/quwahara/items/9c4e5fbda421cfcb09ad)を参照してください。

PowerShellコマンドで `gradle -version` と打って、それっぽい返事が返ってきたら完了です。



# IntelliJのインストール

[IntelliJのWebサイト](https://www.jetbrains.com/)より、IntelliJをダウンロードしてインストールします。

1. https://www.jetbrains.com/idea/download/#section=windows からIntelliJのCommunity版をダウンロードします。
1. ダウンロードしたexeファイルを実行しインストールします。
1. インストールしたら終了します。



# Gitコマンドのインストール

Gitコマンドをインストールしてください。

方法は省略します。
各自調べてください。

どうしても嫌だ、という信念のある方は、飛ばして次に行ってください。
僕は悲しみますが、止められません。



# このリポジトリのフォークおよびクローン

このリポジトリ https://github.com/Morichan/Retuss を自分のアカウントにフォークしてください。
方法は省略します。

もし僕のリポジトリと合わせる気が無いなら、そのままクローンして構いません。
個人的にはフォークしてくれるとありがたいですが......

もし、Gitコマンドをインストールしなかった場合は、 https://github.com/morichan/retuss における右端でZIPファイルをダウンロードし、任意のディレクトリに配置してください。

Gitコマンドをインストールしている場合は、次のコマンドでクローンします。

```sh
git clone フォークしたあなたのリポジトリのURL
```

__ここで注意です。__

RETUSSの最新版はJava11で開発しているため、上記のコマンドだけでは望んだバージョンのRETUSSをクローン出来ません。
Gitコマンドで履歴を指定してクローンしてください。

また、ブランチを切って別版として開発を進めることをオススメします。
OpenJDK9およびOpenJDK10と最新版のRETUSSは相性が良くないため、個人的にも同じブランチに戻すのは私が躊躇してしまうという理由のためです。

頼むから最新版で、OpenJDK11で、是非とも開発してください！



# IntelliJの既存システム展開でRETUSSのbuild.gradleの選択

IntelliJを初めて起動した場合は「Import Project」を、既に別のファイルを作成済みの場合は「File」メニューの「Open」メニューを選択してください。

そこから、先ほどクローンまたはダウンロードしたディレクトリに存在するbuild.gradleを選択してください。

次々出てくると思いますが、何も考えずに次を選択していけばいいと思います。
設定ファイルは上書きした方が幸せになれると思います。

Gradleのビルド（正確には依存Jarファイルのダウンロード）に時間がかかるため、しばらくお待ちください。

また、時々Windowsファイアウォールで許可してくださいというダイアログが立ち上がることがありますが、プライベートネットワークであれば許可してください。
......まさかパブリックネットワークで設定している人はいないと信じています。


# ビルドコマンドの作成

[僕が書いたQiitaの記事の節](https://qiita.com/Morichan/items/aa651d07fa8c8e0aad38#詰みポイント2-動いているのかどうかわからない)も参照してください。

Gradleでbuildできるように設定します。

PowerShellのコマンドであれば、次のコマンドを実行すると、 `build\libs\` ディレクトリ下にretuss-0.0.1.jarファイルができると思います。

```sh
gradle build
```

次のコマンドで実行してみましょう。

```sh
java -jar retuss-0.0.1.jar
```
