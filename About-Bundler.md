# Bundlerについて
> Bundlerは、gemの依存グラフを自動的に管理し、開発中に使っているgemセットと全く同じものを他のデベロッパーや本番サーバーも使うようにしてくれる。
必要なgemは、Gemfileというファイルで指定する。Bundlerは、指示を受けると必要なすべてのgemとそれらの依存関係をインストールする。
また、依存グラフ全体を格納するGemfile.lockというファイルを作成、更新する。

要するにgem(ライブラリ)管理ツール。


調べる  
> [http://qiita.com/r-fujiwara/items/faf643d6e8abf36cdff5](http://qiita.com/r-fujiwara/items/faf643d6e8abf36cdff5)


## Bundlerのインストール
```
$ gem install bundler
```

## Gemfileの作成
```
$ bundle init
```
作成されたGemfileに記述することでgemの管理を行う。

# gemを作成する
この記事に従ってやってみる。  
> [http://qiita.com/sawanoboly/items/ede7715c605e5822ad22](http://qiita.com/sawanoboly/items/ede7715c605e5822ad22)  

## bundlerのversion
```
$ gem list bundler

*** LOCAL GEMS ***

bundler (1.13.2)
```

## hello_gemの作成
hello_gemというgemを作ってみる。  
$HOMEにmakeGemというディレクトリを作成、移動して`bundle gem {gem name}`を実行する。  
テストはminitest、MITライセンスとcode of conduct はともにyを選択。プライベートgemなので両方ともnでよかったかも。  
```
$ mkdir makeGem
$ cd makeGem

$ bundle gem hello_gem
Creating gem 'hello_gem'...
Do you want to generate tests with your gem?
Type 'rspec' or 'minitest' to generate those test files now and in the future. rspec/minitest/(none): minitest
Do you want to license your code permissively under the MIT license?
This means that any other developer or company will be legally allowed to use your code for free as long as they admit you created it. You can read more about the MIT license at http://choosealicense.com/licenses/mit. y/(n): y
MIT License enabled in config
Do you want to include a code of conduct in gems you generate?
Codes of conduct can increase contributions to your project by contributors who prefer collaborative, safe spaces. You can read more about the code of conduct at contributor-covenant.org. Having a code of conduct means agreeing to the responsibility of enforcing it, so be sure that you are prepared to do that. Be sure that your email address is specified as a contact in the generated code of conduct so that people know who to contact in case of a violation. For suggestions about how to enforce codes of conduct, see http://bit.ly/coc-enforcement. y/(n): y
Code of conduct enabled in config
      create  hello_gem/Gemfile
      create  hello_gem/.gitignore
      create  hello_gem/lib/hello_gem.rb
      create  hello_gem/lib/hello_gem/version.rb
      create  hello_gem/hello_gem.gemspec
      create  hello_gem/Rakefile
      create  hello_gem/README.md
      create  hello_gem/bin/console
      create  hello_gem/bin/setup
      create  hello_gem/.travis.yml
      create  hello_gem/test/test_helper.rb
      create  hello_gem/test/hello_gem_test.rb
      create  hello_gem/LICENSE.txt
      create  hello_gem/CODE_OF_CONDUCT.md
Initializing git repo in $HOME/makeGem/hello_gem
```

## hello_gemのコードを記述
$HOME/makeGem/hello_gem/lib/hello_gem.rb
```ruby
require "hello_gem/version"

module HelloGem
  def self.greeting(message)
    "Hello,#{message}"
  end
end
```

## hello_gemのテスト
greetingメソッドのテストを追記。  
$HOME/makeGem/hello_gem/test/hello_gem_test.rb
```ruby
require 'test_helper'

class HelloGemTest < Minitest::Test
  def test_that_it_has_a_version_number
    refute_nil ::HelloGem::VERSION
  end

  def test_greeting
    message = "test"
    expected = "Hello,test"
    actual = HelloGem::greeting(message)

    assert_equal(expected,actual,"greeting message")
  end
end
```
`rake test`でテストを実施することができる。
```
$ cd $HOME/makeGem/hello_gem/
$ rake test
Run options: --seed 50029

# Running:

..

Finished in 0.001631s, 1226.2716 runs/s, 1226.2716 assertions/s.

2 runs, 2 assertions, 0 failures, 0 errors, 0 skips
```


## hello_gemをビルド
```
$ cd $HOME/makeGem/hello_gem/
$ rake build
hello_gem 0.1.0 built to pkg/hello_gem-0.1.0.gem.
```

pkgディレクトリにバージョンごとのgemが作成される。  
```
$ cd pkg/
$ ls
hello_gem-0.1.0.gem
```  



## バージョン変更
バージョンをアップデートしたい時はこのファイルを修正する。  
$HOME/makeGem/hello_gem/version.rb  
```ruby
module HelloGem
  VERSION = "0.1.1"
end
```

これでもう一回ビルドし直すと新しいバージョンのパッケージが作成される。  

## hello_gemのインストール
`gem install`でビルドしたgemを指定しインストールすると、システム側にインストールされる。
システム側とは、rbenv環境でRubyのバージョンが2.3.1の場合は以下となる。  
$HOME/.rbenv/versions/2.3.1/lib/ruby/gems/2.3.0/gems
```
$ cd $HOME/makeGem/hello_gem/
$ gem install -l pkg/hello_gem-0.1.1.gem -V
```
gem help installでオプションの意味が確認できる。
- -l オプションでローカルを指定。
- -Vオプションはverbose。出力内容が細かい。  


## 確認
```
$ gem list hello_gem

*** LOCAL GEMS ***

hello_gem (0.1.1)
```

## 実行
```
$ ruby -e "require 'hello_gem'; puts HelloGem.greeting('test')"
Hello,test
```

できた！

# ローカルGemをBundlerで使ってみる
## 事前準備
先ほどシステムにインストールしたhello_gemを一旦アンインストールする。
```
$ gem uninstall hello_gem
```
hello_gemを使用する側のスクリプトを作成するために`$HOME/my_first_gem`というディレクトリを作成する。
```
$ cd ~
$ mkdir my_first_gem
$ cd my_first_gem/
```

## Bundlerからローカルのgemのインストール
`bundle init` でGemfileを作成し以下の通り記述する。  
:pathにローカルパスを指定  
Gemfile  
```Gemfile
# frozen_string_literal: true
source "https://rubygems.org"

# gem "rails"

gem "hello_gem", :path => '$HOME/makeGem/hello_gem'
```


### インストールする
```
$ bundle install
Resolving dependencies...
Using hello_gem 0.1.1 from source at `$HOME/makeGem/hello_gem`
Using bundler 1.13.2
Bundle complete! 1 Gemfile dependency, 2 gems now installed.
Use `bundle show [gemname]` to see where a bundled gem is installed.
```

### 確認
```
$ bundle show hello_gem
$HOME/makeGem/hello_gem

$ bundle list
Gems included by the bundle:
  * bundler (1.13.2)
  * hello_gem (0.1.1)
```
指定したパスがそのままインストール先となるみたい。

## Gemfileで指定したgemをアプリケーションで使う
"bundler/setup"をrequireしてからgemをrequireする。
```ruby
require 'bundler/setup'
require 'hello_gem'
```

Gemfileにたくさんのgemが書かれている場合、定義されているすべてのgemをロードすることもできる。
```ruby
require 'bundler/setup'
Bundler.require
```

### hello_gemをロードして実行するスクリプト
$HOME/my_first_gem/use_hello_gem.rb
```ruby
require 'bundler/setup'
require 'hello_gem'

message = "world!"
puts HelloGem.greeting(message)
```

### 実行結果
```
$ ruby use_hello_gem.rb 
Hello,world!
```

### gemのグループ化
Gemfileを以下の通り書き換える。  
Gmailのgemをロードするようにし、Test環境でのみhello_gemが読み込まれるようにしてみる。  
Gemfile
```Gemfile
# frozen_string_literal: true
source "https://rubygems.org"

# gem "rails"

gem "gmail","0.6.0"

group :test do
  gem "hello_gem", "0.1.1", :path => '$HOME/makeGem/hello_gem'
end
```

もう一回インストールしてGmailのgemをインストールする。
```
$ bundle install
Using oauth 0.5.1
Using mime-types-data 3.2016.0521
Using hello_gem 0.1.1 from source at `$HOME/makeGem/hello_gem`
Using bundler 1.13.2
Using gmail_xoauth 0.4.2
Using mime-types 3.1
Using mail 2.6.4
Using gmail 0.6.0
Bundle complete! 2 Gemfile dependencies, 8 gems now installed.
Use `bundle show [gemname]` to see where a bundled gem is installed.

$ bundle list
Gems included by the bundle:
  * bundler (1.13.2)
  * gmail (0.6.0)
  * gmail_xoauth (0.4.2)
  * hello_gem (0.1.1)
  * mail (2.6.4)
  * mime-types (3.1)
  * mime-types-data (3.2016.0521)
  * oauth (0.5.1)
```

ちなみに、bundle installでrubygemsを参照した場合(remote)は以下にインストールされる。
$HOME/.rbenv/versions/2.3.1/lib/ruby/gems/2.3.0/gems/{gem name}

#### グループ化したgemをロードする場合
$HOME/my_first_gem/use_hello_gem.rb  
Bundler.requireの引数にグループ名(:test)を付与することでhello_gemがロードされる。
```ruby
require 'bundler/setup'
Bundler.require
Bundler.require(:test)

p Gmail.methods(false)
p HelloGem.methods(false)

message = "world!"
puts HelloGem.greeting(message)
```

#### 実行結果
gmailとhello_gemともにメソッドが取得でき、実行もできる。
```
$ ruby use_hello_gem.rb
[:new, :connect, :new!, :connect!]
[:greeting]
Hello,world!
```

一方

#### グループ化したgemをロードしない場合
$HOME/my_first_gem/unnecessary_hello_gem.rb

Bundler.requireのみだとグループ名(:test)に指定したgemはロードされない。
```ruby
require 'bundler/setup'
Bundler.require

p Gmail.methods(false)
p HelloGem.methods(false)

message = "world!"
puts HelloGem.greeting(message)
```

#### 実行結果
gmailのgemはメソッド名が出力されるが、hello_gemはロードされていないことがわかる。メソッド実行もNoMethodErrorとなっている。
```
$ ruby unnecessary_hello_gem.rb
[:new, :connect, :new!, :connect!]
[]
unnecessary_hello_gem.rb:8:in `<main>': undefined method `greeting' for HelloGem:Module (NoMethodError)
```

# GitHubからgemをインストールする
一人で開発している場合はローカルパスを指定しても問題はないが、複数人でも参照できるようGitHubへアップしてみた。  
[hello-gem](https://github.com/spr-yoshida/hello-gem)  
そして[GitHub](https://github.com/spr-yoshida/hello-gem)からBundlerでインストールをしてみる。  
Gemfile
```
gem "hello_gem", git: "git://github.com/spr-yoshida/hello-gem.git", branch: "master"
```

`bundle install`でgitを参照した場合、以下にインストールされる。どうやらGit経由だとbundler以下に格納されるようだ。  
$HOME/.rbenv/versions/2.3.1/lib/ruby/gems/2.3.0/bundler/gems/{gem name}

# プロジェクトごとにgemをインストールする
`bundle install`時にパスを指定すると指定したパスにインストールすることができる。
```
$ $ cd ~/my_first_gem/
$ bundle install --path vendor/bundler
```
bundle install --path指定でrubygemsを参照した場合は以下にインストールされる。  
$HOME/{project}/vendor/bundle/ruby/2.3.0/gems/{gem name}  

bundle install --path指定でgitを参照した場合は以下にインストールされる。  
$HOME/{project}/vendor/bundle/ruby/2.3.0/bundler/gems/{gem nema}  


# gemのインストールについてまとめ(.rbenv環境 ruby version2.3.1)
いろいろなパターンがあることが分かったので雑にまとめてみる。

## gem install した場合
システムにインストールされる。  
$HOME/.rbenv/versions/2.3.1/lib/ruby/gems/2.3.0/gems/{gem name}  

## Bundlerでインストールした場合

### `bundle install` した場合
* rubygemsからinstallした場合システム(`gem install`と同様)  
$HOME/.rbenv/versions/2.3.1/lib/ruby/gems/2.3.0/gems/{gem name}  

* git経由でinstallした場合はシステムのbundler以下に格納される。バージョンを指定しないと見つからないケースあり。  
$HOME/.rbenv/versions/2.3.1/lib/ruby/gems/2.3.0/bundler/gems/{gem name}  

### `bundle install --path (/vendor/bundleを指定)` した場合
* rubygemsからinstallした場合プロジェクトパス以下に格納  
$HOME/{project}/vendor/bundle/ruby/2.3.0/gems/{gem name}  
* git経由でinstallした場合プロジェクトパスのbundler以下に格納  
$HOME/{project}/vendor/bundle/ruby/2.3.0/bundler/gems/{gem name}  

インストール先は`bundle show {gem name}`で確認できる。  
Gemfileでローカルパスを指定した場合は何の場合も指定したローカルパスを参照する  

