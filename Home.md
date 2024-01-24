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

# そのほか
## texページ設定
`main.tex` 内では、ページ設定が2種類あり、下記のものが有効になっている。
```
% (すぐ上の行を使わないとき用)
\makeatletter
% \setlength{\voffset}{0.5truecm} % old 上余白 (1)
% \setlength{\oddsidemargin}{7.0truemm} % old 左余白 (3): 25.4mm + 7.0mm = 32.4mm
\setlength{\oddsidemargin}{4.6truemm} % 左余白: 25.4mm + 4.6mm = 30mm, 13pt
% \setlength{\evensidemargin}{-5.5truemm} % old 偶数頁左余白 (3): 25.4 - 5.5mm = 19.9mm, jreportなので不要?
% \setlength{\topmargin}{-1truecm} % old (4)
\setlength{\topmargin}{-23pt} % -12pt+(-11pt) = -23pt, 8.1mm (4)
% \setlength{\headsep}{2truecm} % old 上余白 (6)
\setlength{\headsep}{25pt} % 8.81mm, 12pt+14pt=25pt (6), 上余白30mmになるように設定した
% \setlength{\textheight}{22truecm} % old (7)
\setlength{\textheight}{672pt} % 845pt-85pt*2, 237truemm (7), 下余白30mmになるように設定した
% \setlength{\textwidth}{15truecm} % old (8)
\setlength{\textwidth}{441pt} % (8) 155truemm, 右余白25mmになるように設定した
% \setlength{\footskip}{25truemm} % old (11)
\setlength{\footskip}{30pt} % 10.5pt+19.5pt=30pt, 10.6mm(11), ページ数の位置
% 1pt = 0.35mm
\makeatother
```
もう一つは
```
% \usepackage[top=30truemm,bottom=30truemm,left=30truemm,right=20truemm]{geometry} % 余白設定
```
となっており、両方同じ内容(厳密に言うと微妙に異なる)の設定であるが、どちらか不要になったものは消去(コメントアウト)してよい。

## tex内のコマンド
[環境構築手順書](https://github.com/HasegawaTetsuo/TeXinstall)内でも何個か紹介されているが、ここでもいくつか触れる。google, chatGPTに聞くのもあり。

* \chapter, \section, \subsection

章，節を書くときに使う．番号は自動でつく．
```
\chapter{序章} % 第1章 序章
\section{背景} % 1.1 背景
\subsection{} % 1.1.1 
```
`\chapter*{}と書くと，章番号が付かない．この方法は参考文献のページでは使えない可能性があるため注意.

* \label \ref

相互参照．文書の章や図にlabelコマンド付けると，その図の番号，章の番号を自動で入力してくれる．

以下のサンプルは図を配置するとき
```
図\ref{hogehoge}に，今日の晩御飯の献立の図を示す． % (コンパイル時，図の個数に応じて) 「図1.1に，......」と表示される．

\begin{figure}[H]
	\centering % 中央に配置
 	\includegraphics[width=150mm]{image/hogehoge.png} % 挿入する図のファイル
        \caption{図のタイトル}
	\label{hogehoge} % これがラベル
\end{table}

```

## ファイルを分けて原稿を書く
main.tex内に直書きすることもできるが，\input を使うことで，個別に原稿を書いて，コンパイル時に結合するという方法もある．

```
\begin{document}

\pagenumbering{roman}
\title{}
\author{}
\date{\today}
\maketitle

\tableofcontents
\thispagestyle{empty}

\input{chapter/chapter1} % 第1章のtexファイル
\input{chapter/chapter2}
\input{chapter/chapter3}

\end{document}
```

表についても，この方式で個別のファイルで作ることができる．