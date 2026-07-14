# 業務管理システム — Bootstrap（環境セットアップ）

## 概要

OpenShift クラスタ上に業務管理システムの GitOps 環境を構築するための
セットアップ用マニフェスト集です。

以下のリソースをクラスタに適用することで、
ArgoCD によるアプリケーションの自動デプロイ基盤が整います。

## ファイル一覧

| ファイル | リソース種別 | 説明 |
|---------|-----------|------|
| `operators.yaml` | Subscription | OpenShift Pipelines（Tekton）と OpenShift GitOps（ArgoCD）の Operator をインストール |
| `appproject-bizapp.yaml` | AppProject | ArgoCD のプロジェクト定義。ソースリポジトリ・デプロイ先・許可リソースを制限 |
| `argocd-app-dev.yaml` | Application | 開発環境のアプリケーションデプロイ用 ArgoCD Application |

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

### 前提条件

- OpenShift 4.x クラスタへのクラスタ管理者アクセス
- `oc` CLI がインストール済み

### ステップ 1: Operator のインストール

```bash
oc apply -f operators.yaml
oc get csv -n openshift-operators -w
```

Operator のインストール完了まで数分待ちます。
`Succeeded` が表示されたら次のステップへ進みます。

### ステップ 2: ArgoCD にリポジトリアクセス権限を設定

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

### ステップ 3: AppProject の適用

```bash
oc apply -f appproject-bizapp.yaml
```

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
