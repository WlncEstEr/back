# Way API

Base path: `/way`

All endpoints require authorization.

## GET /way
- Returns: `wayCode[]`

```bash
curl "$HOST/way" -H "Authorization: Bearer $TOKEN"
```

## POST /way
- Body: `CreateWayDto`
- Returns: created `wayCode`

```bash
curl -X POST "$HOST/way" \
  -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{"way_code":"W1"}'
```

## DELETE /way/:id
- Param `id`: string (way_code)
- Returns: deleted `wayCode`

```bash
curl -X DELETE "$HOST/way/W1" -H "Authorization: Bearer $TOKEN"
```
