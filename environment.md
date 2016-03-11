## 開発環境構築
ローカルのターミナルで以下の操作を実行してください。

```sh
git clone https://github.com/yochiyochirb/kajaeru.git
cd kajaeru

bundle install --without production

cp config/database.yml.sample config/database.yml
# config/database.yml を自分の環境にあわせて適宜修正する（基本的には何もしなくても動くはず）
cp config/application.yml.sample config/application.yml

bin/rails db:create db:migrate db:seed
```

2.サーバを起動します。

```sh
bin/rails server
```