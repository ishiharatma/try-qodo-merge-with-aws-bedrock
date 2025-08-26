# xxx

[![🇯🇵 日本語](https://img.shields.io/badge/%F0%9F%87%AF%F0%9F%87%B5-日本語-white)](./README.ja.md) [![🇺🇸 English](https://img.shields.io/badge/%F0%9F%87%BA%F0%9F%87%B8-English-white)](./README.md)


## 前提条件

- AWS アカウントで使用する基盤モデル (FM) へのアクセスをリクエストが完了していること
  - [Amazon Bedrock の開始方法](https://docs.aws.amazon.com/ja_jp/bedrock/latest/userguide/getting-started.html)
- AWS CDKの実行環境が構築されていること
  - [AWS CDK の開始方法](https://docs.aws.amazon.com/ja_jp/cdk/v2/guide/getting-started.html)

## GitHubシークレット作成

PR-Agent を Amazon Bedrock と連携させるために、GitHub シークレット に AWS の設定値を登録します。
「Settings > Secrets and variables > Actions」を選択し、「New repository secret」から、下記をシークレットを追加します。

| シークレット名 | 設定値 |
| --- | --- |
| AWS_REGION | ap-northeast-1 |
| AWS_ROLE_ARN | arn:aws:iam::<AWS アカウントID>:role/github-action-assume-role |

```sh
gh secret set AWS_REGION --body "ap-northeast-1"
gh secret set AWS_ROLE_ARN --body "<IAMロールのARN>"
gh secret list
```

## 設定ファイル「.pr_agent.toml」のカスタマイズ

リポジトリのルートディレクトリにある「.pr_agent.toml」をカスタマイズします。

`config`セクションの以下にモデルIDを指定します。クロスリージョン推論のモデルを使用する場合は、「Inference > Cross-region inference」から確認します。

- model
- model_turbo
- fallback_models

AWS CLIでベースモデルの一覧を確認する例：

```sh
aws bedrock list-foundation-models | \
  jq -r '.modelSummaries[] | select(.inferenceTypesSupported[] == "ON_DEMAND") | [
    .modelName,
    .providerName,
    .modelId,
    .modelArn,
    (.inputModalities | join(" ")),
    (.outputModalities | join(" ")),
    .modelLifecycle.status
  ] | @tsv' | column -t -s $'\t'
```

AWS CLIでクロスリージョン推論の推論プロファイルを確認する例：

```sh
aws bedrock list-inference-profiles --type-equals SYSTEM_DEFINED | \
  jq -r '.inferenceProfileSummaries[] | [
    .inferenceProfileName,
    .inferenceProfileId,
    .inferenceProfileArn,
    .status
  ] | @tsv' | column -t -s $'\t'
```

## デプロイ

AWS CDKで初めてデプロイする場合は、以下のコマンドを実行します。

```sh
cdk bootstrap
```

その後、デプロイを実行します。

```sh
cdk deploy
```

## 動作確認

設定を行ったブランチに対して、プルリクエストを作成します。
PR-Agent がコメントを投稿し、プルリクエストの説明やレビュー内容に応じてコードの修正提案を行います。
