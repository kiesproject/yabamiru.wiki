# DB構成
## Table
- ### Task
タスクを保存するテーブル(data class)

| カラム名 | 型 | primary | 備考 |
----|----|----|---- 
| taskId | Long | 〇 | autoIncrement |
| title | String |  |   |
| weight | Int |  |   |
| deadLine | Long |  | 時間をTime型(Long型)で保存 |
| memo | String |  |   |
| isActive | boolean |  |  現行のタスクかを判断するためのflg |

- ### Tag
タグを保存するテーブル

| カラム名 | 型 | primary | 備考 |
----|----|----|---- 
| tagId | Long | 〇 | autoIncrement |
| name | String |  |   |
| color | Int |  |  RGBをInt型で保存 |

- ### TaskTags
タスクに関連付けられたタグを保存するテーブル

| カラム名 | 型 | primary | 備考 |
----|----|----|---- 
| taskId | Long | 〇 |  |
| tagId | Long | 〇 |  | 

## Relation(1対多の関係を表すクラス)
- ### TaskAndTaskTags
  - Taskとそれに関連したTaskTagsを保持します。

- ### TagAndTaskTags
  - Tagとそれに関連したTaskTagsを保持します。

## Dao(Query)
- 全部LiveDataで返してます。  

- ### TaskDao

| 関数名 | 引数 | 返り値 | 説明 |
----|----|----|----
| getAll |  | List＜Task＞ |  |
| getById | taskId:Long | Task | taskIdで検索 |
| loadTaskAndTaskTags | taskId:Long | TaskAndTaskTags | taskIdで紐づけられたTaskとTaskTagsを取得 |
| loadTaskAndTaskTagsByTaskId | taskId:Long | TaskAndTaskTags | taskIdで紐づけられたTaskとTaskTagsを取得 |
| update |  | Task |  |
| insert |  | vararg Task |  |
| delete |  | Task | 関連したTaskTagsのrowも自動的に削除されます。 |

- ### TagDao

| 関数名 | 引数 | 返り値 | 説明 |
----|----|----|----
| getAll |  | List＜Tag＞ |  |
| getById | tagId:Long | Tag | tagIDで検索 |
| loadTagAndTaskTags | tagId:Long | TagAndTasTags | tagIDで紐づけられたTagとTaskTagsを取得 |
| update |  | Tag |  |
| insert |  | vararg Tag |  |
| delete |  | Tag | 連したTaskTagsがある場合はExceptionを返します。 |

- ### TaskTagsDao

| 関数名 | 引数 | 返り値 | 説明 |
----|----|----|----
| getAll |  | List＜TaskTags＞ |  |
| getById | taskId:Long | TaskTags | taskIDで検索 |
| update |  | TaskTags |  |
| insert |  | vararg TaskTags |  |
| delete |  | TaskTags |  |

- ### 備考
- TaskでDeleteを実行すると、関連したTaskTagsのrowも自動的に削除されます。
- TagでDeleteを実行すると、関連したTaskTagsがある場合はExceptionを返します。