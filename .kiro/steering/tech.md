# 技術方針・アーキテクチャ（RFP準拠）
## 1. アーキテクチャ全体図
```mermaid
graph LR
CF[CloudFront + WAF] --> S3FE[S3<br/>Webフロントエンド]
UI[Web UI / Supplier Portal] --> CF
CF --> API[API Gateway/ALB]
UI --> AUTH[Cognito/SSO + MFA]
API --> SVC[App Services<br/>ECS/Fargate or Lambda]
Scheduler[EventBridge Scheduler] --> BATCH[Batch処理 ECS]
BATCH --> OBJ
SVC --> DB[(Aurora PostgreSQL<br/>Multi-AZ + Read Replica)]
SVC --> CACHE[(ElastiCache Redis)]
SVC --> MQ[EventBridge/SQS+DLQ]
SVC --> OBJ[S3 SSE-KMS<br/>帳票/エクスポート]
SVC --> ADAPT[Integration Adapters<br/>EDI/BMS, WMS, ERP]
SVC --> SEC[Secrets Manager/KMS]
OBS[CloudWatch/X-Ray<br/>Metrics/Logs/Trace] --> SVC
OBS --> BATCH
GUARD[GuardDuty/Inspector<br/>SecurityHub] -.監視.-> SVC
VPE[VPC Endpoints<br/>PrivateLink] -.-> DB
DB --> BATCH
VPE -.-> OBJ
VPE -.-> SEC
```

## 2. 基本原則
- マネージド優先（ECS/Fargate or Lambda、Aurora、S3、SQS、EventBridge、Step Functions、API Gateway/ALB、CloudFront+WAF、Cognito/SSO）
- IaC徹底（CDK/CloudFormation/Terraformのいずれか）
- 可観測性標準化（メトリクス/ログ/トレース、相関ID、SLI/SLO）
- セキュリティ・バイ・デザイン（ゼロトラスト前提、最小権限、暗号化）

## 3. 参照アーキテクチャ
### 3.1 リクエスト・フロー
- Client → CloudFront+WAF → ALB/API Gateway → App Services（ECS or Lambda）→ Aurora/S3/SQS/EventBridge
- 仕入先向けはWeb-EDI/証明書ベース、B2B APIはAPIキー/MTLS/OIDCで保護
- WebフロントエンドはS3にホスティング。

### 3.2 イベント駆動
- 在庫更新・検収完了・請求受領などを EventBridge トピックに発行
- 非同期処理は SQS キュー＋DLQ、冪等キーで二重排除

### 3.3　スケジュール起動
- EventBridge Schedulerで定時バッチ実行

## 4. サービス分割
- Procurement Service：発注案/承認/PO発行（同期API＋`EVT-PO-ISSUED`）
- Receiving Service：ASN取込/入荷検収（`EVT-RECEIVED`）
- Reconciliation Service：3点照合、差異ワークフロー（同期API＋`EVT-RECONCILED`）
- Integration Adapters：EDI/BMS、WMS、ERP（変換/再送/監査）
- Reporting/KPI：ETL to S3/Glue、集計API、ダッシュボード

## 5. データベース/ストレージ
- Aurora PostgreSQL（マルチAZ、リードレプリカ、PITR）
- S3（帳票・エクスポート、バージョニング、SSE-KMS）
- キャッシュ：必要時に ElastiCache（Redis）で読み取りを補助

## 6. セキュリティ
- 認証：Cognito/IdP連携（OIDC/SAML）、MFA必須、役割ベースRBAC
- 秘密情報：Secrets Manager
- 暗号化：KMS、TLS1.2+、PrivateLink/VPC Endpoints
- セキュリティ運用：WAF、GuardDuty、Inspector、Config、SecurityHub

## 7. CI/CD & 品質
- Pipeline：Build → Static Analysis → SCA/Vuln Scan → Unit/Contract → Deploy（Dev/Stg/Prod）→ Blue/Green or Canary
- Quality Gates：Coverage、Lint、依存脆弱性、パフォーマンス予算
- テスト：契約テスト（IF）、負荷・耐障害、セキュリティ診断、回帰

## 8. 可観測性
- ログ：JSON構造化、相関ID（traceId/spanId）、PIIマスキング
- メトリクス：RED/USE、ビジネスKPI（欠品率/自動照合率）
- トレース：分散トレーシング（X-Ray/OTel）
- アラート：SLO違反の早期警戒（予兆検知含む）、自動チケット化

## 9. デリバリー/運用
- SRE Runbook、オンコールSLA、変更管理（標準/通常/緊急）
- キャパ/コスト最適化：RI/SP、スケジュールドスケール、無駄な常駐排除
- DR：RPO ≤ 5分、RTO ≤ 30分、四半期演習

## 10. データ移行
- スキーマ差分設計、整合性チェック、移行リハ（≥2回）
- カットオーバー：フェーズド or Big Bang を比較、ロールバック手順明文化

## 11. 性能/スケールの前提
- 同時500ユーザー、ピーク3倍でも SLO維持
- 一括編集 2万行/操作、検証～適用 ≤ 10s（非同期確定通知）
