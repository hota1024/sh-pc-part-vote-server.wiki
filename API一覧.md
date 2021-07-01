<details><summary>ユーザ登録</summary><div>

# ユーザ登録

## HTTP

| 項目 | 値 |
|:---:|:----|
| HTTP Method | `POST` |
| URL | `/auth/register` |
| Header | `Content-Type: application/json` |

## リクエスト

| 名前 | 型 | バリデーション |
|:---:|:----|:----|
| email | `string` | `メールアドレス` `一意性` |
| password | `string` | `文字数が6以上` `文字数が32以下` |
| Header | `Content-Type: application/json` |  |

```json
// 例
{
  "email": "test@example.com",
  "password": "hogehogefugafuga"
}
```

## レスポンス

| 名前 | 型 |
|:---:|:----|
| user | `user` |
| token | `string` |
| Header | `Content-Type: application/json` |

```json
// 例
{
  "user": {
    "id": "<uuid>",
    "email": "test@example.com"
  },
  "token": "<jwt_token>"
}
```

</div></details>
