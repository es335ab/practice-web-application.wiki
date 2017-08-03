## `get /api/v1/article/:id`：記事詳細情報を取得するAPI

```
{
  id : int,
  title : string,
  description : string,
  category_id : int,
  category_name : string,
  user_id : int,
  user_name : string,
  tags [
    {
      id : int,
      name : string
    },
    {
      id : int,
      name : string
    }
    、、、
  ],
  items : [
    {
      id : int,
      kind : int,
      content : json
    },
    {
      id : int,
      kind : int,
      content : json
    },
    、、、
  ]
}
```

## `post /api/v1/article_item`：記事アイテムを新規追加するAPI

```
{
  title : string,
  description : string,
  category_id : int,
  user_id : int,
  tags [
    {
      id : int,
      name : string
    },
    {
      id : int,
      name : string
    }
    、、、
  ],
  items : [
    {
      id : int,
      kind : int,
      content : json
    },
    {
      id : int,
      kind : int,
      content : json
    },
    、、、
  ]
}
```

## `update /api/v1/article_item/:id`：記事アイテムを更新するAPI

```
{
  id : int,
  title : string,
  description : string,
  category_id : int,
  user_id : int,
  tags [
    {
      id : int,
      name : string
    },
    {
      id : int,
      name : string
    }
    、、、
  ],
  items : [
    {
      id : int,
      kind : int,
      content : json
    },
    {
      id : int,
      kind : int,
      content : json
    },
    、、、
  ]
}
```

- `delete /api/v1/article_item/:id`：記事アイテムを削除するAPI

```
パラメータなし
```