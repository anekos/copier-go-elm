# go+elm copier テンプレート

Go（JSON API・静的配信）と Elm（SPA）のアプリを作る [copier](https://copier.readthedocs.io/) テンプレート。
`samples/pen-manager-2nd` の構成をもとにしている。

```sh
copier copy --trust path/to/go+elm my-app
```

`--trust` は `_tasks`（`git init` と `go mod tidy`）を走らせるため。

## 質問

| 質問                  | 既定値                                  |                                                    |
|-----------------------|-----------------------------------------|----------------------------------------------------|
| `project_name`        | —                                       | バイナリ名・`cmd/<name>`・Docker イメージ名         |
| `project_title`       | `project_name`                          | 画面・タブ・manifest に出す名前                    |
| `project_description` | 空                                      |                                                    |
| `module_name`         | `project_name`                          | Go のモジュール名                                  |
| `env_prefix`          | `project_name` を大文字・`_` にしたもの | `<PREFIX>_LISTEN` などの接頭辞                     |
| `port`                | `8080`                                  |                                                    |
| `go_version`          | `1.27`                                  |                                                    |
| `elm_version`         | `0.19.2`                                |                                                    |
| `use_postgres`        | `true`                                  | `db/`（埋め込みスキーマ・起動時適用）と `internal/store/` |
| `db_schema`           | `project_name`（`_` 区切り）            | PostgreSQL のスキーマ名                            |
| `use_openapi`         | `true`                                  | ルート表から `GET /api/openapi.json` を生成        |
| `use_docker`          | `true`                                  | `Dockerfile`、`make image` / `make push`           |
| `use_nomad`           | `true`                                  | `make deploy`（Nomad ロール更新・ジョブ再起動）     |

## 生成されるもの

- `cmd/<name>/main.go`: フラグ / 環境変数で設定、graceful shutdown
- `internal/server/`: ルート表、`/api/version`・`/api/health`、SPA フォールバック付きの静的配信、テスト
- `web/`: `Browser.application` の Elm 雛形（ルーティング・`/api/version` の取得）、CSS（ライト / ダーク）、manifest
- `Makefile`、`scripts/dev.sh`（ポーリングで再ビルド・再起動）、`.env.sample`
- `.claude/`: 停止時に gofmt / go vet / elm make / go test を走らせる hook
