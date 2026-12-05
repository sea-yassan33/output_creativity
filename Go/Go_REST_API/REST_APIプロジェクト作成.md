# 【GO】REST APIプロジェクト作成方法

- net/httpパッケージを使用したREST APIを構築

> ディレクトリ構成

```sh
project
├── internal/
│   └── sample/
│        └─ sample.go
├── main.go
├── go.mod
└── go.sum
```

> net/httpパッケージについて

| パッケージ | pkg.go.dev |
|---|---|
| net/http | https://pkg.go.dev/net/http |

## 1.モジュール作成

```sh
cd project
go mod init project-api
```

## 2.ハンドラー・ルーティングを作成

- project/internal/sample/sample.go

```go
package sample

import (
	"net/http"
)

// Handler はsampleのハンドラー
type Handler struct{}

// NewHandler は Handler を作成
func NewHandler() *Handler {
	return &Handler{}
}

// Register はルーティングを登録
func (h *Handler) Register(mux *http.ServeMux) {
	mux.HandleFunc("GET /hello", h.Hello)
}

// http.ResponseWriter: レスポンス
// *http.Request: リクエスト
// Hello は "Hello, Go!" を返す
func (h *Handler) Hello(w http.ResponseWriter, r *http.Request) {
    // ステータを200でセット
	w.WriteHeader(http.StatusOK)
	// w.Writeはバイト列で受け取る必要がある
	w.Write([]byte("Hello, Go!"))
}
```

> ステータス

| 定数 | 数値 | 用途 |
|---|---|---|
| `http.StatusOK` | 200 | 成功（取得・更新） |
| `http.StatusCreated` | 201 | 登録成功（POST） |
| `http.StatusNoContent` | 204 | 成功したが返す本文がない（DELETE） |
| `http.StatusBadRequest` | 400 | リクエストの形式が間違っている（idが数値でない、JSONが壊れているなど） |
| `http.StatusNotFound` | 404 | データが見つからない |
| `http.StatusConflict` | 409 | 重複している（同じISBNがすでにあるなど） |
| `http.StatusUnprocessableEntity` | 422 | 入力値のチェックでエラー（タイトルが空など） |
| `http.StatusInternalServerError` | 500 | サーバー内部のエラー（DBエラーなど） |

## 3.main.go作成

- project/main.go

```go
package main

import (
	"context"
	"log"
	"net/http"

    "project-api/internal/sample"
)

func main() {

	// 新規ルーティング
	mux := http.NewServeMux()

	// GET: /hello
	// mux.HandleFunc("GET /hello", helloHandler)
	sample.NewHandler().Register(mux)

	log.Println("サーバー起動: http://localhost:8000")

	// http.ListenAndServe(":8000", mux):サーバー応答
	log.Fatal(http.ListenAndServe(":8000", mux))
}

```

## 4.サーバー起動

```sh
## 整理
go mod tidy

## サーバー実行
go run .
```

```txt
ブラウザで http://localhost:8000/hello を開く

Hello, Go! と表示されれば成功
```
