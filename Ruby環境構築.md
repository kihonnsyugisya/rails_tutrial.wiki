whichコマンドを活用すること
パスが正しく通ってるか確認できる

# rubyのインストール
brew install rbenv ruby -build  

以下を./zshrcにvimで追記した　　
export PATH=~/.rbenv/shims:/usr/local/bin:$PATH
eval "$(rbenv init -)"
なぜかzshrｃの先頭に書いていると、ローカルのrubyにパスが通っててうまくいかなかったので、最後に書くとうまくパスが通った

source ~/.zshrc  

rbenv install --list 
 
brew install libyaml 
Ruby3.2.0以上をインストールするときは、libyamlも必要
  
rbenv install 3.2.1
  
rbenv global 3.2.1  

Railsはbundleをインストールしてそれを経由してプロジェクトごとで管理する

