## Issue
基本的には Issue テンプレートを選択して、それに沿って作成する。

- Assigneers：アサインするメンバーを選択（一旦先に Issue だけ作成する場合は、なしで作成しても OK）
- Labels：Issue 内容に応じたものをつける

主な使用ラベル
- environment：開発環境や本番環境など、環境に関するもの
- enhancement：機能新規・改修開発
- bug：バグ報告～確認修正
- documentation：Wiki 作成 Issue

## プルリクエスト
こちらも基本的にはテンプレートに沿って作成。

関連する Issue 番号を必ず記載しておくこと。  
デフォルトブランチにマージとともにクローズしたい場合は、`closes #1` などとする。

- Reviewers：レビュワーを指定する場合は指定
- Assigneers：アサインしたメンバーを選択
- Labels：プルリク内容に応じたものをつける

主な使用ラベルについては Issue と同様。

## ブランチ
### フロー
GitHub Flow をベースとする。  
main ブランチが常に最新。  
main ブランチから開発ブランチを切り、main ブランチにプルリクを出すようにする。

### 開発ブランチ命名規則
命名規則：[カテゴリ]/[Issue 番号]-[内容概要単語（複数単語時はアンダースコア区切り）]  
↓  
例：Issue 番号 1 のモック作成  
feature/1-mock_ui

主なカテゴリ
- environment：環境整備
- feature：機能新規・改修開発
- bugfix：バグ修正
- refactor：リファクタリング（機能改修の中でリファクタリングも兼ねるなどであれば、feature の方で OK）
- update：ライブラリ等のアップデート対応

## コミットメッセージ
[How to Write a Git Commit Message](https://chris.beams.io/posts/git-commit/) をベースとする。  
これも基本的にはテンプレ記載の内容に応じて入力し、Issue 番号と紐づけるようにすること。

```
# ==== Format ====
# type: Subject(#issue)
#
# Commit body...
```