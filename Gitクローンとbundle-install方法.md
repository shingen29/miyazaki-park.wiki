## Git Clone
お手持ちの開発環境の特定のディレクトリで

$ git clone https://github.com/shingen29/miyazaki-park.git

もしくは（sshキーを共有してくれた方は）

$ git clone git@github.com:shingen29/miyazaki-park.git

## bundle install
$ bundle install --path vendor/bundle --jobs=4

（--path vendor/bundle オプションを指定することでカレントディレクトリのみにbundle installすることができます）

（--jobs=4 オプションを指定することでbundle installの速度が速まります）

## railsサーバー起動
$ rails server 

※Cloud9の人は

$ rails server -b $IP -p $PORT

してrailsが起動するか確認する。
