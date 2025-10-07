# Auth API

Base path: `/auth`

## POST /auth/login
- Body: `AuthDto`
- Returns: `{ user, docs, accessToken, refreshToken }`
- Notes: Sets `refreshToken` cookie via `Set-Cookie`.

Example:
```bash
curl -X POST "$HOST/auth/login" \
  -H 'Content-Type: application/json' \
  -d '{"email":"user@example.com","password":"secret123"}'
```

## POST /auth/register
- Body: `AuthDto`
- Returns: `{ user, accessToken, refreshToken }`

```bash
curl -X POST "$HOST/auth/register" \
  -H 'Content-Type: application/json' \
  -d '{"email":"new@example.com","password":"secret123","name":"Alice"}'
```

## POST /auth/login/access-token
- Reads cookie `refreshToken`
- Returns: `{ user, accessToken, refreshToken }`

```bash
curl -X POST "$HOST/auth/login/access-token" \
  --cookie "refreshToken=<your-refresh>"
```

## POST /auth/logout
- Clears `refreshToken` cookie, returns `true`

```bash
curl -X POST "$HOST/auth/logout"
```
