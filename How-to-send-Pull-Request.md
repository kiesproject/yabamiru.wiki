## はじめに
- yabamiruのリポジトリをcloneする。

## １．機能追加用のブランチを切る  
- developブランチから作業用のブランチを切る。 
- Krakenなら、  
  - 1.developブランチがcurrentであることを確認する。  
  - 2.メニューの[branch]を押す  
  - 3.名前を付ける  
- 名前は何をするためのブランチなのか分かる名前を付けよう！  
  - > ex. メイン画面のレイアウトの追加 ---> add_main_page_layout
    

## ２．機能を追加する  
普通に開発しよう。作成したブランチに切り替えるのを忘れずにね。  
  

## ３．コミットして作ったBranchをリモートリポジトリにpushする
コミットして作ったBranchをリモートリポジトリにpushする。そのまんま。


## ４．GitHub上でプルリクエストを作成する
- yabamiruリポジトリの[code]の画面で、[New pullRequest]を押す。  
- develop <- add_main_page_layout といった風にブランチを選択する。  
- タイトルはどんな機能を追加するかが分かるように  
  - > ex. Add main page Layout  

- 説明には何をしたかとか。Layoutファイルの時とかは画像があるとわかりやすい。
