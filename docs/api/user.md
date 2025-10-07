# User API

Base path: `/user`

Authorization: Bearer access token required for all except `GET /user/lengthuser`.

## GET /user/profile
- Auth: `@Auth()`
- Returns: `{ user, docs }`

```bash
curl "$HOST/user/profile" -H "Authorization: Bearer $TOKEN"
```

## GET /user/lengthuser
- Returns: `boolean` — whether any users exist

```bash
curl "$HOST/user/lengthuser"
```

## GET /user/allusers
- Auth: `@Auth()`
- Returns: `User[]`

```bash
curl "$HOST/user/allusers" -H "Authorization: Bearer $TOKEN"
```

## PUT /user/update
- Auth: `@Auth()`
- Body: `UserDto`
- Returns: `{ name, email, post, phone }`

```bash
curl -X PUT "$HOST/user/update" \
  -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{"name":"New Name"}'
```
