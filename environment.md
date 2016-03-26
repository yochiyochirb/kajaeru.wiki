## 開発環境構築
ローカルのターミナルで以下の操作を実行してください。

```sh
git clone https://github.com/yochiyochirb/kajaeru.git
cd kajaeru

bundle install --without production

cp config/database.yml.sample config/database.yml
# config/database.yml を自分の環境にあわせて適宜修正する（基本的には何もしなくても動くはず）

bin/rails db:create db:migrate db:seed
```

テストが通ることを確認します。

```sh
bin/rails cucumber && bin/rake test
```

サーバを起動して、Kajaeru のトップページが表示できることを確認します。

```sh
bin/rails server
```

