# Tovar API

Base path: `/tovar`

All endpoints require authorization.

## GET /tovar
- Returns: `insideLoads[]`

```bash
curl "$HOST/tovar" -H "Authorization: Bearer $TOKEN"
```

## POST /tovar/create
- Body: `CreateTovarDto`
- Returns: created `insideLoad`

```bash
curl -X POST "$HOST/tovar/create" \
  -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{"inside_load_code":1001,"inside_load_name":"Coal"}'
```

## DELETE /tovar/delete/:id
- Param `id`: number (inside_load_code)
- Returns: deleted `insideLoad`

```bash
curl -X DELETE "$HOST/tovar/delete/1001" -H "Authorization: Bearer $TOKEN"
```
