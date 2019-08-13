## Git操作

Git初心者もしくは操作に自信がない人は以下で慣れてください。

http://k.swd.cc/learnGitBranching-ja/


## ブランチ構成
   
- master

最初のブランチ。基本更新しない。

- dev

masterから派生。開発用ブランチ。このブランチを開発者全員で育てていく。

- dev#xxx

devから派生。開発作業用のブランチ。「xxx」は作業者の名前を記載。作業が完了したら、devブランチにプルリクエストを発行する。

## ワークフロー

![GitWorkFlow](images/GitWorkFlow.png)

①作業担当者が開発作業用ブランチを作成する。

②作業担当者が開発作業用ブランチで製造を行う。

③作業担当者が製造完了後、派生元ブランチに対してプルリクエストを発行する。
レビュー担当者に確認依頼を行う。

④レビュー担当者がプルリクエストの内容を確認する。

　(1)指摘事項がある場合

　　レビュー担当者が指摘事項を記載し、作業担当者にアサインする。作業担当者は②に戻る

　(2)指摘事項がない場合

　　レビュー担当者がレビューが完了した旨のコメントに記載しプルリクエストの内容をマージする。レビュー担当者がマージが完了した開発作業用ブランチを削除する。


## ブランチ作成/プルリクエストまでの手順

- 開発向けブランチを派生させる場合、派生元ブランチを最新化すること。
  ~~~
  $ git checkout dev
  $ git branch 
    * dev
      master
  $ git pull origin dev
  ~~~
- 派生元ブランチからの開発差分を明確化するため、ブランチ作成時に空コミットを行う。
  ~~~
  $ git checkout -b dev#xxx
  $ git commit --allow-empty -m "make pull request"
  ~~~
- 開発作業完了後、以下の手順でローカルブランチを更新する。pull request にてファイル差分の確認を行うこと。以下の手順を行うこと。
  ~~~
  $ git add .
  $ git commit -m "XXXXの実装"
  $ git push origin dev#xxx
  ~~~
- リモートレポジトリのブラウザ上からpull request をdevに発行する。
  派生元ブランチの正当性確認は、第三者(reviewer)が確認を行うこと。
  ~~~
  1.「Pull requests」タブ > 「New pull request」を押下。
  2.以下のように設定し「Create pull request」を押下。
  　 base fork : ${PJ}
  　 base : dev
  　 head fork : ${PJ}
     compare : dev#xxx
  3.作業内容をコメントに記載する。
  ~~~
