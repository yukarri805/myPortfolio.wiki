### Git初期設定

~~~
$ cd ${Git作業ディレクトリ(任意)}
$ git init .
$ git config --global user.name "${Gitに登録しているユーザ名}"
$ git config --global user.email "${Gitに登録しているメールアドレス}"
$ git clone https://github.com/yukarri805/myPortfolio.git
$ cd myPortfolio

devブランチを作成してチェックアウトする
$ git branch dev
$ git checkout dev
$ git branch 
  * dev
    master

リモートのdevブランチをローカルのdevブランチにプルする
$ git pull origin dev
~~~

### Gitプロンプト設定
$ vi ~/.bash_profile
以下を追記
~~~
function parse_git_branch {
    git branch --no-color 2> /dev/null | sed -e '/^[^*]/d' -e 's/* \(.*\)/ [\1]/'
}
function promps {
    # 色は気分で変えたいかもしれないので変数化
    local  BLUE="\[\e[1;34m\]"
    local  RED="\[\e[1;31m\]"
    local  GREEN="\[\e[1;32m\]"
    local  WHITE="\[\e[00m\]"
    local  GRAY="\[\e[1;37m\]"

    case $TERM in
        xterm*) TITLEBAR='\[\e]0;\W\007\]';;
        *)      TITLEBAR="";;
    esac
    local BASE="\u@\h"
    PS1="${TITLEBAR}${GREEN}${BASE}${WHITE}:${BLUE}\W${GREEN}\$(parse_git_branch)${BLUE}\$${WHITE} "
}
promps
~~~
$ source ~/.bash_profile