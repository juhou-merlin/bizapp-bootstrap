# 業務管理システム — Bootstrap（環境セットアップ）

## 概要

OpenShift クラスタ上に業務管理システムの GitOps 環境を構築するための
セットアップ用マニフェスト集です。

以下のリソースをクラスタに適用することで、
ArgoCD によるアプリケーションの自動デプロイ基盤が整います。

## ファイル一覧

| ファイル | リソース種別 | 説明 |
|---------|-----------|------|
| `appproject-bizapp.yaml` | AppProject | ArgoCD のプロジェクト定義。ソースリポジトリ・デプロイ先・許可リソースを制限 |
| `argocd-app-dev.yaml` | Application | 開発環境のアプリケーションデプロイ用 ArgoCD Application |

## 前提条件

- OpenShift 4.x クラスタへのクラスタ管理者アクセス
- `oc` CLI がインストール済み
- **OpenShift Pipelines**（Tekton）Operator がインストール済み
- **OpenShift GitOps**（ArgoCD）Operator がインストール済み

## アーキテクチャ

```
┌──────────────────────────────────────────────────────┐
│ OpenShift クラスタ                                     │
│                                                      │
│  ┌─────────────────────┐                             │
│  │ openshift-gitops NS │                             │
│  │                     │                             │
│  │  AppProject         │    監視        ┌──────────┐ │
│  │  bizapp-app ────────┼──────────────→│ GitHub   │ │
│  │                     │               │ manifests│ │
│  │  Application        │    自動同期    │ -app     │ │
│  │  bizapp-dev ────────┼──────────────→│          │ │
│  └─────────────────────┘               └──────────┘ │
│           │                                          │
│           │ デプロイ                                   │
│           ▼                                          │
│  ┌─────────────────────┐                             │
│  │ bizapp NS           │                             │
│  │                     │                             │
│  │  Backend            │                             │
│  │  (Spring Boot)      │                             │
│  │                     │                             │
│  │  Frontend           │                             │
│  │  (Next.js)          │                             │
│  └─────────────────────┘                             │
└──────────────────────────────────────────────────────┘
```

## セットアップ手順

### ステップ 1: ArgoCD にリポジトリアクセス権限を設定

プライベートリポジトリの場合、ArgoCD がアクセスするための認証情報を登録します。

```bash
oc -n openshift-gitops create secret generic bizapp-app-repo-secret \
  --from-literal=url=https://github.com/juhou-merlin/bizapp-manifests-app.git \
  --from-literal=username=<GIT_USERNAME> \
  --from-literal=password=<GIT_TOKEN> \
  --type=Opaque

oc -n openshift-gitops label secret bizapp-app-repo-secret \
  argocd.argoproj.io/secret-type=repository
```

パブリックリポジトリの場合、このステップはスキップできます。

### ステップ 2: AppProject の適用

```bash
oc apply -f appproject-bizapp.yaml
```

### ステップ 3: デプロイ先 Namespace の管理権限を確認

ArgoCD Application Controller が `bizapp` Namespace に Service、Deployment、
Route などを作成するには、対象 Namespace の管理権限が必要です。

`bizapp-manifests-app` リポジトリの `base/namespace.yaml` に次のラベルが
設定されている場合、OpenShift GitOps Operator が必要な Role と RoleBinding を
自動的に作成するため、追加の権限設定は不要です。

```yaml
metadata:
  labels:
    argocd.argoproj.io/managed-by: openshift-gitops
```

既存 Namespace を使用するなどの理由でこのラベルが設定されていない場合は、
次のコマンドで Application Controller に `bizapp` Namespace の `admin` 権限を
付与してください。

```bash
oc adm policy add-role-to-user admin \
  system:serviceaccount:openshift-gitops:openshift-gitops-argocd-application-controller \
  -n bizapp
```

このコマンドは、上記 `managed-by` ラベルによる権限設定が利用できない場合にのみ
実行します。

### ステップ 4: Application の適用

```bash
oc apply -f argocd-app-dev.yaml
```

ArgoCD が自動的にマニフェストリポジトリを同期し、
バックエンドとフロントエンドのアプリケーションをデプロイします。

### デプロイ状態の確認

```bash
# ArgoCD Application の同期状態を確認
oc get application -n openshift-gitops

# ArgoCD Web UI にアクセス
oc get route openshift-gitops-server -n openshift-gitops -o jsonpath='{.spec.host}'

# デプロイされた Pod を確認
oc get pods -n bizapp
```

## AppProject による権限制限

`appproject-bizapp.yaml` で定義する `bizapp-app` AppProject は、
以下の制限を適用します。

| 制限項目 | 設定内容 |
|---------|---------|
| ソースリポジトリ | `bizapp-manifests-app` リポジトリのみ許可 |
| デプロイ先 | 同一クラスタの `bizapp` Namespace のみ |
| クラスタスコープリソース | Namespace の自動作成のみ許可 |
| Namespace スコープリソース | コアリソース、apps、Route のみ許可 |

## 関連リポジトリ

| リポジトリ | 用途 |
|-----------|------|
| [bizapp-backend](https://github.com/juhou-merlin/bizapp-backend) | バックエンドソースコード（Spring Boot） |
| [bizapp-frontend](https://github.com/juhou-merlin/bizapp-frontend) | フロントエンドソースコード（Next.js） |
| [bizapp-manifests-app](https://github.com/juhou-merlin/bizapp-manifests-app) | アプリ用マニフェスト（Kustomize） |
| [bizapp-manifests-cicd](https://github.com/juhou-merlin/bizapp-manifests-cicd) | CI/CD パイプライン定義（Tekton） |
