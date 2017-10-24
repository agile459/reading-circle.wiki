# Git操作について

## Wikiのページ追加、更新
Wikiはブラウザから直接編集でOKです。  
Code用のリポジトリと違って、Wikiのリソースをfork/PRする機能はありません。（たぶん  

ローカルにクローンしたい場合は、  
`$ git clone https://github.com/agile459/reading-circle.wiki.git`  
これでできます。  

## コード用リポジトリのfork/clone
1. githubページの右上のforkボタンをクリックして自分のgithubアカウントにフォークします。
1. 自分のgithubアカウントで、フォークしたリポジトリのページを開きます。
1. 手元にクローンします。  
`$ git clone https://github.com/(your account)/reading-circle.git`
1. オリジナルのリポジトリをローカルのリポジトリ（フォークしてクローンしたもの）に追加します。  
`git remote add upstream git@github.com:agile459/reading-circle.git`  
これで、オリジナルのリポジトリに更新があった場合、ローカルのリポジトリで通知を受けることができます。  
1. オリジナルの更新をfork/cloneしたローカルリポジトリに反映  
`git fetch upstream`  
`git merge upstream/master`  
もしくは、  
`git pull upstream master`  

## コード用リポジトリのPR
1. ローカルで更新または追加したファイルを　commit, pushします。  
(githubの自分のアカウントのリポジトリが更新されます。
1. githubの自分のアカウントでPR(Pull Request)を作成します。  
githubのページで `New pull request` ボタンをクリック
1. オリジナルのリポジトリでマージ
PRを受け取ったら、内容を確認して適宜マージします。

## forkしないPR
reading-circleのような軽量リポジトリの場合。  
例えば、ブラウザからREADME.mdを直接編集して、  
編集エリアの下にある `Commit changes` をクリックすると、  
ここで new branch を作ってPRを送ることができます。