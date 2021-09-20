## recipes

| カラム名 | 属性 | 役割 |
| ---- | ---- | ---- |
| id | bigInteger | 投稿のID |
| recipe_title | string | レシピのタイトル。NOT NULL |
| content | text | レシピに対する思いを自由に書けるフリースペース。　NOT NULL |
| serving | bigInteger | 何人分かを示す。1〜10人前までを選択可能　NOT NULL |
| ingredient | string/nullable（null許容 |レシピに必要な材料を記入。NOT NULL|
| seasoning | string/nullable（null許容 | レシピに必要な調味料を記入する。NUllもOK |
| step_content | string/nullable（null許容） | 調理手順その１。NUllもOK |
| step_content2 | string/nullable（null許容 | 調理手順その2。NUllもOK|
| step_content3 | string/nullable（null許容 | 調理手順その3。NUllもOK |
| step_content4 | string/nullable（null許容 | 調理手順その4。NUllもOK |
| step_content5 | string/nullable（null許容 | 調理手順その5。NUllもOK |
| step_content6 | string/nullable（null許容 | 調理手順その6。NUllもOK |
| cooking_point | string/nullable（null許容 | 調理のポイント。NUllもOK |
| user_id | bigInteger/unsigned() | レシピを投稿したユーザーのID。外部キー制約 |
| created_at | data | 作成日時 |
| updated_at | data | 更新日時 |

> マイグレーションを実行する際にuser_idにunsignedをつけないとエラーが発生する

**中間テーブルを使うか迷っている**
* cookingtime_id: bigInteger
* category_id: int 
> $table->enum('level', ['easy', 'hard']); ENUMカラムでやれそうだけど、調理時間なんかにテーブルを設けていいもんなのか迷いどころではある

## users

| カラム名 | 属性 | 役割 |
| ---- | ---- | ---- |
| id | bigInteger/unsigned（整数カラムを符号なしに設定(MySQL)）| ユーザーを識別するID |
| name | string/unique(ユニーク制約) | ユーザー名|
| email | string/unique(ユニーク制約) | メールアドレス |
| email_verified_at | data | あとで調べる |
| password | string/nullable（null許容） | パスワード |
| profile_image | string/nullable（null許容） | プロフィールアイコン画像 |
| self_introduction | text/nullable（null許容） | 自己紹介 |
| rememberToken | 最大100文字の文字列/nullable（null許容）| このカラムに値があると時間が経っても自動的にログアウトされない |
| created_at | data | 作成日時 |
| updated_at | data | 更新日時 |




## 


| カラム名 | 属性 | 役割 |
| ---- | ---- | ---- |
| Text | Text | Text |
| Text | Text | Text |