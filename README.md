# fullstack-lab-infra

学習用のタスク管理アプリ [fullstack-lab](https://github.com/ht-0328/fullstack-lab) を、AWS で動かすためのインフラのリポジトリです。

- 今あるもの: 道具のコンテナ（AWS CLI と Terraform を入れたコンテナ）と、CI
- Terraform のコード（`*.tf`）: このリポジトリには、まだ無い
- AWS CLI: AWS をコマンドで操作するツール
- Terraform: AWS の構成をコードで書いて、そのとおりに作るツール
- サブモジュール: fullstack-lab の `infra/`
- 作るものの設計: fullstack-lab の [docs/design/infra/](https://github.com/ht-0328/fullstack-lab/blob/main/docs/design/infra/README.md)
- 作る順序と進み具合: issue [fullstack-lab#13](https://github.com/ht-0328/fullstack-lab/issues/13)

## フォルダ構成

```
infra/
├── Dockerfile      # 道具のコンテナのイメージ
├── compose.yaml    # 道具のコンテナの起動の定義
└── .gitignore      # git に入れないファイルの指定
```

## 道具のコンテナ

- AWS CLI と Terraform は、ホストに入れません。[Dockerfile](Dockerfile) のイメージに入れます。
- コンテナの中に入り、公式のドキュメントのとおりにコマンドを打ちます。

```bash
cd infra                        # fullstack-lab から使うとき。このリポジトリの直下で打つ
docker compose run --rm tools   # 中のシェルに入る（初回はイメージを作る）
```

- 入ると、プロンプトが `[tools] /work$` に変わります。
- `exit` で出ます。出ると、コンテナは消えます（`--rm` を付けているため）。

| 項目 | 内容 |
|---|---|
| バージョン | AWS CLI 2.39.3、Terraform 1.17.1。[Dockerfile](Dockerfile) の 2 つの `FROM` のタグで固定する |
| イメージの作り直し | Dockerfile を変えたら、`docker compose run --rm --build tools` |
| 作業ディレクトリ | コンテナの `/work`。このリポジトリの直下と同じ場所 |
| 実行ユーザー | ホストのユーザー（既定は uid 1000）。違うときは、環境変数 `HOST_UID` と `HOST_GID` で指定する |
| リージョン | `ap-northeast-1`（[compose.yaml](compose.yaml) の `AWS_REGION`） |

## AWS へのログイン

初めて使うときと、期限が切れたときに、コンテナの中で次のコマンドを打ちます。

```bash
aws login --remote
aws sts get-caller-identity   # Arn が user/Administrator で終われば成功
```

1. 表示された URL を、ホストのブラウザで開きます。
2. IAM ユーザーでサインインします。アカウント ID、ユーザー名、パスワードの順に入力します。
3. ブラウザに出たコードをターミナルに貼り、Enter を押します。

- パスワードは、ブラウザにだけ入力します。ターミナルには入力しません。
- 手元から AWS を操作しない日は、`aws logout` で、保存した認証情報を消せます。

### ログインの有効期限

- 認証情報は、ホストの `~/.aws` に保存されます。コンテナには `/home/infra/.aws` として渡します。
- そのため、コンテナを消しても、イメージを作り直しても、ログインは残ります。

| 状況 | 再ログイン |
|---|---|
| `exit` でコンテナを出て、また入る | 不要 |
| イメージを作り直す | 不要 |
| 15 分ごとに認証情報の期限が切れる | 不要。AWS CLI が自動で更新する |
| サインインから最大 12 時間が過ぎる（IAM ユーザーのセッションの長さ） | 必要。`aws` や `terraform` が認証エラーで止まる |
| ホストの `~/.aws/login/cache` を消す | 必要 |

期限は、AWS の文書「[Login for AWS local development using console credentials](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-sign-in.html)」に書かれています。

## git に入れないファイル

このリポジトリは公開しています。次のものは、git にもログにも出しません。

- アカウント ID
- アクセスキー
- `~/.aws` の中身（ログインの認証情報）
- state（`*.tfstate`。Terraform が、作ったリソースを記録するファイル）
- `backend.hcl`（state を置くバケットの名前を書くファイル）

`.terraform/`、`*.tfstate`、`backend.hcl` は、[.gitignore](.gitignore) で除いています。

## CI

[.github/workflows/ci.yml](.github/workflows/ci.yml) は、PR と main への push で、次の 3 つを確かめます。

- 道具のコンテナのイメージを作れること
- Terraform のコードの書式が揃っていること（`terraform fmt -check`）
- Terraform のコードに構文の誤りが無いこと（`*.tf` のあるディレクトリごとに `terraform validate`）

CI は、AWS に接続しません。認証情報を使わずに、書き方の誤りだけを確かめます。手元で同じ確認をするときは、コンテナの中で `terraform fmt -check -recursive` を打ちます。
