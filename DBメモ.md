## Recipes

| カラム名 | 属性 | 役割 |
| ---- | ---- | ---- |
| id | bigInteger | 投稿のID |
| recipe_title | string | レシピのタイトル。NOT NULL |
| content | text | レシピに対する思いを自由に書けるフリースペース。　NOT NULL |
| serving | bigInteger | 何人分かを示す。1〜10人前までを選択可能 |
| ingredient | string |レシピに必要な材料を記入 |
| seasoning | string | レシピに必要な調味料を記入する |
| step_content | string | 調理手順その１。NUllもOK |
| step_content2 | string | 調理手順その2。NUllもOK|
| step_content3 | string | 調理手順その3。NUllもOK |
| step_content4 | string | 調理手順その4。NUllもOK |
| step_content5 | string | 調理手順その5。NUllもOK |
| step_content6 | string | 調理手順その6。NUllもOK |
| cooking_point | string | 調理のポイント。NUllもOK |
| user_id | bigInteger | レシピを投稿したユーザーのID。外部キー制約 |
| created_at | data | 作成日時 |
| updated_at | data | 更新日時 |

**中間テーブルを使うか迷っている**
* cookingtime_id: bigInteger
* category_id: int 
> $table->enum('level', ['easy', 'hard']); ENUMカラムでやれそうだけど、調理時間なんかにテーブルを設けていいもんなのか迷いどころではある

## User

| カラム名 | 属性 | 役割 |
| ---- | ---- | ---- |
| Text | Text | Text |
| Text | Text | Text |


## 


| カラム名 | 属性 | 役割 |
| ---- | ---- | ---- |
| Text | Text | Text |
| Text | Text | Text |