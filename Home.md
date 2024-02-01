# local [~b218が使用]
## texliveのインストール

[環境構築手順書](https://github.com/HasegawaTetsuo/TeXinstall)

上記ページの`導入編`、`基本編`を参照し、インストールしてください。先輩ありがとうございます。

## 執筆環境
vscode、またはtexliveのアプリで執筆可能(筆者は使用していない)。

## terminal(コマンドプロンプト)で使用するコマンド
一通り執筆後、以下のコマンドを該当のファイル(.tex)がある場所で実行する。

コンパイル: `uplatex xxx.tex`

コンパイルが成功すると、texと同名のauxファイル、dviファイル、logファイルが出力される。
その中のdviファイルを使用し、以下のコマンドを実行する。

pdf生成: `dvipdfmx xxx.dvi`

任意の名前でpdf生成: `dvipdfmx xxx.dvi -o ccc.pdf`

### 補足
従来では`platex` ([環境構築手順書](https://github.com/HasegawaTetsuo/TeXinstall)でも使われている)が、unicode対応の`uplatex`も存在する(今回採用している方)。コンパイル時にエラーが発生した場合はもう片割れのコマンドを使用してほしい。一方で `pLaTeX` 類は日本語対応TeXの中では古い部類に入り、近年では新しい系統のTeXが登場しており、新しい系統のTeXへの乗り換えを推奨している記事も存在する。

# browser [b219が使用]
## overleafのアカウント登録

https://ja.overleaf.com/

### サブスク
* 学生プランで登録すると、自分＋6人（のはず）が閲覧・編集できるようになる。
* githubと連携してcommit&pushが可能
* 通信負荷にも耐えられるらしい。
* **月9ドルです**

## プロジェクト作成と追加ファイル
latexmkrcというファイルを別途作成し、プロジェクト内に配置すること。拡張子は不要。
メニューからコンパイラを選択し、`LaTex` に変更する。
以上の設定後、作成文書が映るようになる。