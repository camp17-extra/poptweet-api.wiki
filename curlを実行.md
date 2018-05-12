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