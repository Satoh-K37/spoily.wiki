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

**`git push -f origin <Branch name>`**
> 強制的にPushする


## ブランチの運用
main->本番環境に対応するブランチ
feature->開発用ブランチ

featureブランチは原則的にmainブランチにmergeしたら消す。
ただし、現在作業中のブランチの一つ前のブランチは一応残しておく。

main、作業中のfeatureブランチ、一つ前のfeatureブランチ。


## 参考サイト
### git rebaseに関するサイト
* [ git rebase -i でコミットをまとめて履歴を綺麗にしよう！](https://www-creators.com/archives/2850)
* [Git コマンドリファレンス「git-rabase」](https://tracpath.com/docs/git-rebase/)
* [【Git】プルリクエスト前に複数のコミットを1つにまとめてコミットログを読みやすくする](https://qiita.com/y_u_i_c_h_i/items/4a1a005ee1ebff97379d)
* [git rebase についてまとめてみた](https://qiita.com/KTakata/items/d33185fc0457c08654a5)
### イラスト等
* [Aboutページで使ったイラストサイト様](https://undraw.co/illustrations)
* [アイコン](http://flat-icon-design.com/?tag=%E5%8B%95%E7%89%A9&paged=2)