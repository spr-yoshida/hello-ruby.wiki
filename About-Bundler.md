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
テストはminitest、MITライセンスとcode of conduct はともにyを選択。プライベートgemなので両方ともnでよかったかも。  
```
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
Initializing git repo in /Users/spry/Src/projects/ruby/makeGem/hello_gem
```

## hello_gemのコードを記述
hello_gem.rb
```ruby
require "hello_gem/version"

module HelloGem
  def self.greeting(message)
    "Hello,#{message}"
  end
end
```


## hello_gemをビルド
```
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
hello_gem/version.rb  
バージョンをアップデートしたい時はこのファイルを修正する。
```ruby
module HelloGem
  VERSION = "0.1.1"
end
```

これでもう一回ビルドし直すと新しいバージョンのパッケージが作成される。  

## hello_gemのインストール
システム側にインストールされる。
```
$ gem install -l pkg/hello_gem-0.1.1.gem -V
```


## 確認
```
$ gem list hello_gem`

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
先ほどシステムにインストールしたhello_gemを一旦アンインストールする。
```
$ gem uninstall hello_gem
```

## Bundlerからgemのインストール
`bundle init` でGemfileを作成し以下の通り記述する。  
:pathにローカルパスを指定  
Gemfile  
```Gemfile
# frozen_string_literal: true
source "https://rubygems.org"

# gem "rails"

gem "hello_gem", :path => '/Users/spry/Src/projects/ruby/makeGem/hello_gem'
```


### インストールする
```
$ bundle install
Resolving dependencies...
Using hello_gem 0.1.1 from source at `/Users/spry/Src/projects/ruby/makeGem/hello_gem`
Using bundler 1.13.2
Bundle complete! 1 Gemfile dependency, 2 gems now installed.
Use `bundle show [gemname]` to see where a bundled gem is installed.
```

### 確認
```
$ bundle show hello_gem
/Users/spry/Src/projects/ruby/makeGem/hello_gem

$ bundle list
Gems included by the bundle:
  * bundler (1.13.2)
  * hello_gem (0.1.1)
```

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
use_hello_gem.rb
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
  gem "hello_gem", "0.1.1", :path => '/Users/spry/Src/projects/ruby/makeGem/hello_gem'
end
```

もう一回インストールしてGmailのgemをインストールする。
```
$ bundle install
Using oauth 0.5.1
Using mime-types-data 3.2016.0521
Using hello_gem 0.1.1 from source at `/Users/spry/Src/projects/ruby/makeGem/hello_gem`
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

#### グループ化したgemをロードする場合
use_hello_gem.rb  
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
unnecessary_hello_gem.rb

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
