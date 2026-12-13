## こんにちは、陳方方です 👋

AWS のインフラエンジニアを目指しています。設計して Terraform で作り、障害を入れて測り、直すところまでやるのが好きです。

<a href="https://www.credly.com/badges/be6efe30-e12e-465c-a708-a1c324f1becd"><img src="https://images.credly.com/images/2d84e428-9078-49b6-a804-13c15383d0de/linkedin_thumb_image.png" width="120" alt="AWS Certified Solutions Architect – Professional" title="AWS Certified Solutions Architect – Professional"></a>
<a href="https://www.credly.com/badges/5e000d49-0547-4cb8-b280-6de13eb6d2a7"><img src="https://images.credly.com/images/53acdae5-d69f-4dda-b650-d02ed7a50dd7/linkedin_thumb_image.png" width="120" alt="AWS Certified Security – Specialty" title="AWS Certified Security – Specialty"></a>

### ポートフォリオ

**[aws-infra](https://github.com/576657922/aws-infra)**：CloudFront（VPC オリジン）+ ECS Fargate + RDS を Terraform と GitHub Actions（OIDC）で構築し、AWS FIS で障害試験を実施。RDS フェイルオーバー時に全面停止（77 秒）が起きることを見つけて修正し、再試験で `/health` の失敗を 0 件にしました。基本設計書・パラメータシート・試験成績書も同梱しています。

### 技術記事（Zenn）

- [RDS のフェイルオーバーで、DB を見ないはずの /health まで落ちた話](https://zenn.dev/chinn/articles/c3f478f4012830)
- [Reachability Analyzer で宛先を IGW にしたら、NAT 経由の経路まで「到達不可」になった](https://zenn.dev/chinn/articles/7093eba544470a)

### よく使う技術

AWS（ECS / RDS / CloudFront / WAF / CloudWatch / FIS / Organizations）・Terraform・GitHub Actions・Docker・Python・k6

### オープンソースへの貢献

マージされたプルリクエスト

- **[aws/aws-cdk-cli](https://github.com/aws/aws-cdk-cli)**：[fix(cli): cdk migrate --from-scan fails when stdout is not a terminal](https://github.com/aws/aws-cdk-cli/pull/2146)<br>
  出力先が端末でないとき（CI、パイプ、ファイルへのリダイレクト）に`cdk migrate --from-scan`が異常終了していた不具合を修正。
- **[pulumi/pulumi](https://github.com/pulumi/pulumi)**：[Fix silent `up --plan` failure for whole-resource stack outputs](https://github.com/pulumi/pulumi/pull/25629)<br>
  スタック出力にリソースをそのまま渡すと、`pulumi up --plan`がエラーを表示しないまま失敗していた不具合を修正（Node.js SDKとエンジン）。
- **[TencentCloud/TencentDB-Agent-Memory](https://github.com/TencentCloud/TencentDB-Agent-Memory)**：[fix(deploy): brace shell vars before full-width punctuation for bash 3.2](https://github.com/TencentCloud/TencentDB-Agent-Memory/pull/1613)<br>
  macOS標準のbash 3.2では`$VAR`の直後の全角記号が変数名の一部と解釈され、デプロイスクリプトが止まっていた問題を修正（5ファイル13か所）。
- **[labring/FastGPT](https://github.com/labring/FastGPT)**：[fix(deploy): define vector network in v4.14 compose template](https://github.com/labring/FastGPT/pull/7914)<br>
  v4.14とMilvusを選んだワンクリックインストールで、生成されるdocker-compose.ymlが未定義のネットワークを参照し、起動できなかった問題を修正。
- **[srbhr/Resume-Matcher](https://github.com/srbhr/Resume-Matcher)**：[docs: add Windows 11 setup instructions](https://github.com/srbhr/Resume-Matcher/pull/1021)<br>
  Windows 11（PowerShell）向けのセットアップ手順を追加。
