下記の記事を参考に**GitHub Flow**を採用


* [GitHub Flowとは](https://qiita.com/tatane616/items/aec00cdc1b659761cf88)
* [GitHub Issueを用いた開発手順](https://zenn.dev/ogakuzuko/articles/2250f7c7331106)

## コミット時のPrefixルール
* feat: 新しい機能など
* fix: バグの修正
* docs: ドキュメントのみの変更
* style: 空白、フォーマット、セミコロン追加など
* refactor: 仕様に影響がないコード改善(リファクタ)
* perf: パフォーマンス向上関連
* test: テスト関連
* chore: ビルド、補助ツール、ライブラリ関連
* close: issueを閉じるとき

## コマンド
**`git log --graph --oneline`**
> Githubの履歴をグラッフィックで見れるコマンド

## ブランチの運用
main->本番環境に対応するブランチ
feature->開発用ブランチ

featureブランチは原則的にmainブランチにmergeしたら消す。
ただし、現在作業中のブランチの一つ前のブランチは一応残しておく。
