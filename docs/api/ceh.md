# Ceh API

Base path: `/ceh`

All endpoints require authorization.

## GET /ceh
- Returns: `stationCeh[]`

```bash
curl "$HOST/ceh" -H "Authorization: Bearer $TOKEN"
```

## POST /ceh/create
- Body: `CreateCehDto`
- Returns: created `stationCeh`

```bash
curl -X POST "$HOST/ceh/create" \
  -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{"kceh":101,"nceh":"Shop X","shceh":"001"}'
```

## DELETE /ceh/delete/:id
- Param `id`: number (kceh)
- Returns: deleted `stationCeh`

```bash
curl -X DELETE "$HOST/ceh/delete/101" -H "Authorization: BearTOKEN $TOKEN" 
```
