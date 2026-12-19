# 概要

イメージ「python:3.14.11-slim-trixie」を使用してuv、node.jsがインストールされた環境

|        | version |
| ------ | ------- |
| Python | 3.14.11 |
| UV     | 0.13.14 |
| Node   | 26.15.0 |

> バージョン確認
 
```sh
python --version
Python 3.14.11

uv --version
uv 0.13.14

node -v
v26.15.0
```

## ディレクトリ構成

> Host

```sh
./
├── work/
├── .dockerignore
├── .env
├── .gitignore
├── Dockerfile
├── compose.yaml
└── README.md
```

## .env.example

```sh
# プロジェクト名：小文字英数字と「-」・「_」のみ。
COMPOSE_PROJECT_NAME=projectname
POSTGRES_USER=example
POSTGRES_PASSWORD=example
POSTGRES_DB=example
```

## compose実行方法

```sh
## Dockrefileのパス
cd {任意のパス}

## ビルド
docker compose build

## コンテナを起動
docker compose up -d

## コンテナ内に入る
docker compose exec work bash

# 終了するとき
docker compose down
```
> Dockerfileを修正した後に再起動

```sh
docker compose down

vi Dockerfile

docker compose build --no-cache
docker compose up -d
docker compose ps
```

> compose.yamlを変更の場合

```sh
docker compose down

vi compose.yaml

docker compose up -d
docker compose ps
```

## postgrase接続方法

## 接続方法

```sh
## DATABASE_URL: postgresql://${POSTGRES_USER}:${POSTGRES_PASSWORD}@db:5432/${POSTGRES_DB}
psql "$DATABASE_URL"
```

## コマンド

|コマンド|何ができるか|
|:----|:----|
|\l|データベースの一覧を表示する|
|\c DB名|指定したデータベースに**接続（切り替え）する|
|\dt|現在のDBにあるテーブル一覧**を表示する|
|\d テーブル名|テーブルの**列構成（型や制約）**を確認する|
|\du|ユーザー（ロール）一覧を表示する|
|\q|psqlを**終了（ログアウト）**する|