# Doc API

Base path: `/doc`

All endpoints require authorization.

## GET /doc
- Returns: `{ docs: TransDoc[] }`

```bash
curl "$HOST/doc" -H "Authorization: Bearer $TOKEN"
```

## GET /doc/lastdoc
- Returns: `{ ndoc: string }`

```bash
curl "$HOST/doc/lastdoc" -H "Authorization: Bearer $TOKEN"
```

## POST /doc/create
- Body: `CreateDocDto`
- Returns: created doc

```bash
curl -X POST "$HOST/doc/create" \
  -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "station_otpr":"A","station_nazn":"B","notpr":"...",
    "npol":"...","way_code":"W1","dat_oform":"2024-01-01",
    "dat_ceh_otpr":"","dat_st_otpr":"","dat_st_nazn":"",
    "dat_ceh_nazn":"","usr_ceh_otpr":"","usr_st_otpr":"",
    "usr_st_nazn":"","usr_ceh_nazn":"","user_id":"<id>",
    "status":"draft"
  }'
```

## DELETE /doc/delete/:id
- Param `id`: `string` (ndoc)
- Returns: deleted doc

```bash
curl -X DELETE "$HOST/doc/delete/000000001" -H "Authorization: Bearer $TOKEN"
```

## PUT /doc/update/:id
- Param `id`: `string` (ndoc)
- Body: `UpdateDocDto`
- Returns: updated doc

```bash
curl -X PUT "$HOST/doc/update/000000001" \
  -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{"status":"done"}'
```
