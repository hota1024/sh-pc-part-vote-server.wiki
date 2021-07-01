<details><summary>ユーザ登録</summary><div>

# ユーザ登録

与えられた

- メールアドレス
- パスワード

からユーザを作成し、JWTトークンとユーザオブジェクトを返します。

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

<details><summary>ログイン</summary><div>

# ログイン

与えられた認証情報

- メールアドレス
- パスワード

を検証します。
認証情報が正しい場合、JWTを返します。

## HTTP

| 項目 | 値 |
|:---:|:----|
| HTTP Method | `POST` |
| URL | `/auth/login` |
| Header | `Content-Type: application/json` |

## リクエスト

| 名前 | 型 | バリデーション |
|:---:|:----|:----|
| email | `string` | `メールアドレス` |
| password | `string` | `必須` |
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
| token | `string` |
| Header | `Content-Type: application/json` |

```json
// 例
{
  "token": "<jwt_token>"
}
```

</div></details>

<details><summary>トークン検証</summary><div>

# トークン検証

JWTが正しいものか検証します。
JWTが正しい場合、Payloadをデコードした値を返します。
不正な場合は `401 Unauthorized` を返します。

## HTTP

| 項目 | 値 |
|:---:|:----|
| HTTP Method | `GET` |
| URL | `/auth/me` |
| Header | `Authorization: Bearer <jwt>` |

## レスポンス

`user`

```json
// 例
{
  "id": "<uuid>",
  "email": "test@example.com"
}
```

</div></details>


