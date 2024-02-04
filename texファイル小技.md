# texページ設定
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

# 章と節・相互参照
[環境構築手順書](https://github.com/HasegawaTetsuo/TeXinstall)内でも何個か紹介されているが、ここでもいくつか触れる。google, chatGPTに聞くのもあり。

## \chapter, \section, \subsection

章，節を書くときに使う．番号は自動でつく．
```
\chapter{序章} % 第1章 序章
\section{背景} % 1.1 背景
\subsection{} % 1.1.1
\subsubsection{} % 番号なし 
```
`\chapter*{}`と書くと，章番号が付かない．この方法は参考文献のページでは使えない可能性があるため注意.

## \label \ref

相互参照．文書の章や図にlabelコマンド付けると，その図の番号，章の番号を自動で入力してくれる．

以下のサンプルは図を配置するとき
```
図\ref{hogehoge}に，今日の晩御飯の献立の図を示す． % (コンパイル時，図の個数に応じて) 「図1.1に，......」と表示される．

\begin{figure}[H]
	\centering % 中央に配置
 	\includegraphics[width=150mm]{image/hogehoge.png} % 挿入する図のファイル
        \caption{図のタイトル}
	\label{hogehoge} % これがラベル
\end{figure}

```

# texとファイル構造(overleaf)

main.texファイル内の`\begin{document} ~ \end{document}`内に書かれたものが出力される．
`\input`は，別のtexファイルの内容を挿入するコマンドであり，挿入したいファイルパスを指定すれば，そのtexファイルを挿入することができる．

overleaf内のファイル構造が以下の通りになっているとする．
```
    ├ chapter // 論文各章
    │   └ chapter-1.tex
    ├ image // 画像(表のスクショ) 
    |   └ hoge.png
    ├ table //
    │   └ matrics.tex
    └ main.tex

```
このとき，tableフォルダに配置したmatrics.texを載せたいとき，先述の書式で該当の表を挿入することができる．

## ファイルを分けて原稿を書く: \input
`main.tex`内に直書きすることもできるが，\input を使うことで，個別に原稿を書いて，コンパイル時に結合するという方法もある．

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

```
前節で述べたinputコマンドを使用して表のtexファイルを載せる．その結果を\ref{table-matrics}に示す．

\input{table/table-matrics}

表のファイルは，専用のフォルダを作成すると煩雑になりにくく，管理が楽になることがわかる．


```
```
% matrics.tex

\begin{table}[H]
\centering
\caption{表タイトル}
\label{table-matrics}
\begin{tabular}{|l|r|}
% いろいろ
\end{tabular}
\end{table}
```
`\input`とファイル構造の整理を意識すると，画像や表を含めて原稿の管理が非常に簡単になる．

ただし，画像の挿入では`\input`は使えない（多分）ため，注意すること．

# usepackage

javaやpythonの`import`と同じ．使える文字やコマンドが増えたり，書きたい書式が実現できるなどいろいろある．
基本的にサンプル(`main_sample.tex`)に書かれているものは必要なものと考えてよい(おそらく無くてもいいものもある)．