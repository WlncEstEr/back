# Vagons API

Base path: `/vagons`

All endpoints require authorization.

## GET /vagons
- Returns: `intVagon[]`

```bash
curl "$HOST/vagons" -H "Authorization: Bearer $TOKEN"
```

## POST /vagons/create
- Body: `CreateVagonDto`
- Returns: created `intVagon`

```bash
curl -X POST "$HOST/vagons/create" \
  -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{"nvag":123,"kodtvag":"A","gpod":"B","vesvag":"10","ves_grotp":"9"}'
```

## DELETE /vagons/delete/:id
- Param `id`: number (nvag)
- Returns: deleted `intVagon`

```bash
curl -X DELETE "$HOST/vagons/delete/123" -H "Authorization: Bearer $TOKEN"
```
