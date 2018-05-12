## サインアップ(userの作成)
`curl -v localhost:3001/api/v1/users -d '{"user": {"email": "user1@example.com", "password": "mypass"}}' -H "Content-type: application/json" -H "Accept: application/json"`

<details>

```
$ curl -v localhost:3001/api/v1/users -d '{"user": {"email": "user1@example.com", "password": "mypass"}}' -H "Content-type: application/json" -H "Accept: application/json"
*   Trying ::1...
* Connected to localhost (::1) port 3001 (#0)
> POST /api/v1/users HTTP/1.1
> Host: localhost:3001
> User-Agent: curl/7.43.0
> Content-type: application/json
> Accept: application/json
> Content-Length: 62
>
* upload completely sent off: 62 out of 62 bytes
< HTTP/1.1 200 OK
< Content-Type: application/json; charset=utf-8
< ETag: W/"78a0f2323e34b0b8bcc0477702e8149e"
< Cache-Control: max-age=0, private, must-revalidate
< X-Request-Id: 56843890-f300-4c1b-a935-8be33eaed856
< X-Runtime: 0.319283
< Vary: Origin
< Transfer-Encoding: chunked
<
* Connection #0 to host localhost left intact
{"email":"user1@example.com","token_type":"Bearer","user_id":1,"access_token":"1:4AQJWNyNnd8LpBsaxmdU"}%
```

</details>

## ログイン
`curl -v localhost:3001/api/v1/login -d "email=user1@example.com&password=mypass"`

レスポンスのメッセージボディにある `access_token` を `Authorization` で持ち回すと、認証が必要なAPIを叩けるようになる

<details>

```
$ curl -v localhost:3001/api/v1/login -d "email=user1@example.com&password=mypass"
*   Trying ::1...
* Connected to localhost (::1) port 3001 (#0)
> POST /api/v1/login HTTP/1.1
> Host: localhost:3001
> User-Agent: curl/7.43.0
> Accept: */*
> Content-Length: 39
> Content-Type: application/x-www-form-urlencoded
>
* upload completely sent off: 39 out of 39 bytes
< HTTP/1.1 200 OK
< Content-Type: application/json; charset=utf-8
< ETag: W/"78a0f2323e34b0b8bcc0477702e8149e"
< Cache-Control: max-age=0, private, must-revalidate
< X-Request-Id: aea28650-ea52-4340-8907-7731e146f224
< X-Runtime: 0.147687
< Vary: Origin
< Transfer-Encoding: chunked
<
* Connection #0 to host localhost left intact
{"email":"user1@example.com","token_type":"Bearer","user_id":1,"access_token":"1:4AQJWNyNnd8LpBsaxmdU"}%
```

</details>

## userの詳細
`curl -v localhost:3001/api/v1/users/1 -H "Content-type: application/json" -H "Authorization: 1:4AQJWNyNnd8LpBsaxmdU"`

<details>

```
$ curl -v localhost:3001/api/v1/users/1 -H "Content-type: application/json" -H "Authorization: 1:4AQJWNyNnd8LpBsaxmdU"
*   Trying ::1...
* Connected to localhost (::1) port 3001 (#0)
> GET /api/v1/users/1 HTTP/1.1
> Host: localhost:3001
> User-Agent: curl/7.43.0
> Accept: */*
> Content-type: application/json
> Authorization: 1:4AQJWNyNnd8LpBsaxmdU
>
< HTTP/1.1 200 OK
< Content-Type: application/json; charset=utf-8
< ETag: W/"73f436dee5a93d8c5317df3ebd196ef1"
< Cache-Control: max-age=0, private, must-revalidate
< X-Request-Id: 7bfe2a9e-a187-458f-b70a-935188f0b696
< X-Runtime: 0.011587
< Vary: Origin
< Transfer-Encoding: chunked
<
* Connection #0 to host localhost left intact
{"id":1,"email":"user1@example.com","created_at":"2018-05-12T06:29:17.000Z","updated_at":"2018-05-12T06:29:17.000Z"}%
```

</details>

## tweetを作成
`curl -v -X POST http://localhost:3001/api/v1/tweets -d '{"tweet": {"name": "タイトル", "image": "画像のURL", "text": "説明文", "user_id": 1}}' -H "Content-Type: application/json" -H "Authorization: 1:4AQJWNyNnd8LpBsaxmdU"`

<details>

```
$ curl -v -X POST http://localhost:3001/api/v1/tweets -d '{"tweet": {"name": "タイトル", "image": "画像のURL", "text": "説明文", "user_id": 1}}' -H "Content-Type: application/json" -H "Authorization: 1:4AQJWNyNnd8LpBsaxmdU"
*   Trying ::1...
* Connected to localhost (::1) port 3001 (#0)
> POST /api/v1/tweets HTTP/1.1
> Host: localhost:3001
> User-Agent: curl/7.43.0
> Accept: */*
> Content-Type: application/json
> Authorization: 1:4AQJWNyNnd8LpBsaxmdU
> Content-Length: 95
>
* upload completely sent off: 95 out of 95 bytes
< HTTP/1.1 200 OK
< Content-Type: application/json; charset=utf-8
< ETag: W/"f39c6ff055909cbcc710ffd9fd39fd55"
< Cache-Control: max-age=0, private, must-revalidate
< X-Request-Id: c5a6c284-4a91-4f19-b0eb-692f18b8e3de
< X-Runtime: 0.105468
< Vary: Origin
< Transfer-Encoding: chunked
<
* Connection #0 to host localhost left intact
{"id":1,"name":"タイトル","image":"画像のURL","text":"説明文","user_id":1,"replies":[]}%
```

</details>

## tweetの一覧
`curl -v http://localhost:3001/api/v1/tweets -H "Content-Type: application/json"`

<details>

```
$ curl -v http://localhost:3001/api/v1/tweets -H "Content-Type: application/json"
*   Trying ::1...
* Connected to localhost (::1) port 3001 (#0)
> GET /api/v1/tweets HTTP/1.1
> Host: localhost:3001
> User-Agent: curl/7.43.0
> Accept: */*
> Content-Type: application/json
>
< HTTP/1.1 200 OK
< Content-Type: application/json; charset=utf-8
< ETag: W/"0394543c1146b94b83c858ba911a46ca"
< Cache-Control: max-age=0, private, must-revalidate
< X-Request-Id: 5584813b-0cc6-4da0-9e91-a46d281966c9
< X-Runtime: 0.006271
< Vary: Origin
< Transfer-Encoding: chunked
<
* Connection #0 to host localhost left intact
[{"id":1,"name":"タイトル","image":"画像のURL","text":"説明文","user_id":1}]%
```

</details>

## tweetの詳細
`curl -v http://localhost:3001/api/v1/tweets/1 -H "Content-Type: application/json"`

<details>

```
$ curl -v http://localhost:3001/api/v1/tweets/1 -H "Content-Type: application/json"
*   Trying ::1...
* Connected to localhost (::1) port 3001 (#0)
> GET /api/v1/tweets/1 HTTP/1.1
> Host: localhost:3001
> User-Agent: curl/7.43.0
> Accept: */*
> Content-Type: application/json
>
< HTTP/1.1 200 OK
< Content-Type: application/json; charset=utf-8
< ETag: W/"f39c6ff055909cbcc710ffd9fd39fd55"
< Cache-Control: max-age=0, private, must-revalidate
< X-Request-Id: b703b95a-e41f-4793-8569-e853b7d1d7a9
< X-Runtime: 0.007096
< Vary: Origin
< Transfer-Encoding: chunked
<
* Connection #0 to host localhost left intact
{"id":1,"name":"タイトル","image":"画像のURL","text":"説明文","user_id":1,"replies":[]}%
```

</details>