# インストール

1. [enju_leaf](https://github.com/nabeta/enju_leaf)をインストールします。
2. ソースコードを取得します。
<pre>
$ git clone git://github.com/nabeta/enju_flower.git
</pre>
3. 設定ファイルをコピーします。

<pre>
$ cp config/configatron/production.rb.sample config/configatron/production.rb
$ cp config/initializers/secret_token.rb.sample config/initializers/secret_token.rb
$ cp ../enju_leaf/config/initializers/devise.rb config/initializers/
</pre>

<pre>
$ rake secret
$ vi config/initializers/secret_token.rb
</pre>

<pre>
EnjuFlower::Application.config.secret_token = 'change this'
</pre>
