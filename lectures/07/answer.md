# 第7回 解答

## 演習

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック：

```text
  # aws_lambda_function.chat will be created
  + resource "aws_lambda_function" "chat" {
      + architectures                  = (known after apply)
      + arn                            = (known after apply)
      + code_sha256                    = (known after apply)
      + filename                       = "./.build/chat_lambda.zip"
      + function_name                  = "simplechat-chat"
      + handler                        = "index.lambda_handler"
      + id                             = (known after apply)
      + invoke_arn                     = (known after apply)
      + last_modified                  = (known after apply)
      + memory_size                    = 128
      + package_type                   = "Zip"
      + publish                        = false
      + qualified_arn                  = (known after apply)
      + qualified_invoke_arn           = (known after apply)
      + region                         = "us-east-1"
      + reserved_concurrent_executions = -1
      + response_streaming_invoke_arn  = (known after apply)
      + role                           = (known after apply)
      + runtime                        = "python3.14"
      + signing_job_arn                = (known after apply)
      + signing_profile_version_arn    = (known after apply)
      + skip_destroy                   = false
      + source_code_hash               = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM="
      + source_code_size               = (known after apply)
      + tags_all                       = {
          + "Environment" = "Dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "simplechat"
        }
      + timeout                        = 30
      + version                        = (known after apply)

      + environment {
          + variables = {
              + "MODEL_ID"                = "us.amazon.nova-lite-v1:0"
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::XXXXXXXXXXXX:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }
```

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：E3PNVV2K97NXF0
- STEP 5 のログイン前の API の結果：HTTP/2 401
- STEP 5 の Lambda のログ：

```text
2026-12-06T03:01:12.173000+00:00 2026/12/06/[$LATEST]4473984274b7450cbc0e9fc14b9bad5a Using model: us.amazon.nova-lite-v1:0
2026-12-06T03:01:13.109000+00:00 2026/12/06/[$LATEST]4473984274b7450cbc0e9fc14b9bad5a Bedrock response: {"output": {"message": {"content": [{"text": "クラウドコンピューティングは、インターネットを通じてデータセンターのサーバーやストレージなどのITリソースを利用するサービスです。これにより、企業や個人はハードウェアを購入する代わりに、必要なリソースを柔軟に利用し、コストや管理の負担を大幅に削減できます。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 21, "outputTokens": 74, "totalTokens": 95, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T03:01:13.114000+00:00 2026/12/06/[$LATEST]4473984274b7450cbc0e9fc14b9bad5a REPORT RequestId: 2b204caf-6c0a-4ac1-826f-81881d001898 Duration: 2925.18 ms Billed Duration: 3300 ms Memory Size: 128 MB Max Memory Used: 90 MB Init Duration: 374.01 ms
```

- 気づき・疑問：
Terraformを用いることで、複数のAWSサービスを一括して構築できることを確認した。planとapplyを分けることで、変更内容を事前に確認できる点が重要だと感じた。また、未認証アクセスが401で拒否され、認証機能が正常に動作していることを確認できた。

## 宿題

- どこまで進んだか：基礎

- やったこと：
AWS SSOの設定、Terraformの初期化、デプロイ計画の確認、36個のAWSリソースの構築、AIチャットアプリケーションの動作確認、未認証アクセスの確認、Lambdaのログ取得および月額推論費用の試算を行った。

- 基礎の記録：

#### 動作

2026年12月6日12時01分（日本時間）に動作を確認した。

| 項目 | 結果 |
|---|---|
| 使用モデル | us.amazon.nova-lite-v1:0 |
| 入力トークン数 | 21 |
| 出力トークン数 | 74 |
| 合計トークン数 | 95 |
| Lambda実行時間 | 2925.18 ms |
| 課金対象時間 | 3300 ms |
| 初期化時間 | 374.01 ms |
| 割当メモリ | 128 MB |
| 最大使用メモリ | 90 MB |
| 回答終了理由 | end_turn |
| 未認証アクセス | HTTP/2 401 |

初回の呼び出しでは374.01 msの初期化時間が発生した。回答はトークン上限による強制終了ではなく、正常に終了した。

#### 公開範囲

画面のURLにはインターネット経由でアクセスできるが、AIチャットの利用にはCognitoによる認証が必要である。ログインできるのは事前に許可されたメールアドレスの利用者に限られる。未認証状態でAPIを直接呼び出したところ、HTTP/2 401が返された。教材の構成では自由なサインアップは認められていない。

#### 構成

| AWSサービス | 役割 |
|---|---|
| CloudFront | Webアプリケーションの配信 |
| S3 | フロントエンドのファイル保存 |
| Cognito | 利用者認証 |
| API Gateway | APIの受付と認証の検証 |
| Lambda | バックエンド処理 |
| Bedrock | LLMによる回答生成 |
| CloudWatch Logs | 実行ログの記録 |
| IAM | アクセス権限の管理 |
| state保存用S3 | Terraformの構成管理情報の保存 |

#### 月額試算

利用者100人、1人あたり1日10回、月20日間の利用を仮定した。

- 月間質問数：100 × 10 × 20 = 20,000回
- 1回あたりの入力トークン数：21
- 1回あたりの出力トークン数：74
- 入力単価：0.06 USD／100万トークン
- 出力単価：0.24 USD／100万トークン

| 項目 | 計算式 | 月額費用 |
|---|---|---:|
| 入力 | 20,000 × 21 × 0.06 ÷ 1,000,000 | 0.0252 USD |
| 出力 | 20,000 × 74 × 0.24 ÷ 1,000,000 | 0.3552 USD |
| 合計 | | 0.3804 USD |

料金参照先：
https://aws.amazon.com/bedrock/pricing/

無料利用枠を差し引く前の推論費用を試算した。Lambda、API Gateway、CloudFront、S3、CloudWatch Logsなどの料金は含まない。また、会話履歴の増加に伴い、入力トークン数が増える可能性がある。

- AI ツールを使った箇所と、自分で確かめた範囲：
ChatGPTを使用して環境構築の手順確認、Gitのエラーへの対応、ログの解釈、費用試算および提出内容の整理を行った。AWSへのログイン、Terraformのplanとapply、チャットアプリケーションへのログイン、回答生成、未認証アクセスおよびログ取得は自分で実行して確認した。

- 気づき・疑問：
AIアプリケーションを実際にクラウドへデプロイすることで、開発から公開、認証、運用までの一連の流れを理解できた。特に、ログを用いてトークン数や処理時間を把握し、利用規模に応じた費用を試算できる点が参考になった。今後は、医療分野での利用を想定したセキュリティ対策やアクセス権限の管理についても理解を深めたい。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
- plan の差分（最後の行と、変わるリソース）：
- 変更の前後の結果（同じ質問での違い）：
- 戻し方と、戻した結果：

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：
- API の仕様（認証・リクエストとレスポンスの形）：
- API キーの渡し方：
- 観測した失敗と、その原因・修正の根拠：
- 動作の結果（Lambda のログなど）：
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：
- 2-1 Green の変更：
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：
- 2-1 切り替えたか、切り戻したか、その理由：
- 2-1 切り戻しにかかった時間：
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：
- 2-2 使った AI と、指示（貼り付け）：
- 2-2 ① デプロイの報告と、自分の判断：
- 2-2 ② カナリアの状況の報告と、自分の判断：
- 2-2 ③ 切り替えの報告と、自分の判断：
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：

## 片付け

- 片付けの状況：済（2026年12月6日）
- `terraform destroy` の最後の行：Codespacesの再読み込みによりログが消失したため取得できなかった。ただし、terraform state listで管理対象リソースが0件であることを確認した。
- state 用のバケットの削除（`delete-state-bucket.sh` の実行結果）：

```text
Versions: 11 件を削除しました。
DeleteMarkers: 5 件を削除しました。
バケット simplechat-tfstate-XXXXXXXXXXXX-us-east-1 を削除しました。
```

Terraformの管理対象リソースが残っていないことを確認した後、state保存用S3バケットを削除した。
