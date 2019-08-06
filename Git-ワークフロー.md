### Git操作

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