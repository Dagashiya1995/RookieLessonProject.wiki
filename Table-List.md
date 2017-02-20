# Table List

### User
|名|カラム名|型|制約|例|
|:--:|:--:|:--:|:--:|:--:|
|氏名|name|string|null:false|植勇希|
|学年|grade|string|null:false (Semi&#124;Master)[0-9]{4}|Semi2014|
|学籍番号|snum|stirng|null:false (s)[0-9]{2}(t&#124;g)[0-9]{3}|s14t212|
|パスワード|pass|string|null:false|hogehoge|
|アカウント名|account|string|null:false|ueyuki|
|管理者権限|admin|boolean|defalt:false|true|

### SubjectPage
|名|カラム名|型|制約|例|
|:--:|:--:|:--:|:--:|:--:|
|カテゴリ|category|int|null:false [0-9]|0|
|タイトル|title|string|null:false|hogehoge|
|著者ID|user_id|int|null:false|100|
|作成日|created-at|||2017-02-21|
|更新日|updated-at|||2017-02-22|