# Vagn API

Base path: `/vagn`

All endpoints require authorization.

## GET /vagn
- Returns: `transStr[]`

```bash
curl "$HOST/vagn" -H "Authorization: Bearer $TOKEN"
```

## GET /vagn/:id
- Param `id`: string (num_doc)
- Returns: `transStr[]` (by num_doc)

```bash
curl "$HOST/vagn/123" -H "Authorization: Bearer $TOKEN"
```

## POST /vagn/create
- Body: `CreateVagnDto`
- Returns: created row

```bash
curl -X POST "$HOST/vagn/create" \
  -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "ndoc":"000000001","nvag":1,"inside_load_code":"X",
    "kodtvag":"","gpod":"","vesvag":"","ves_grotp":"",
    "ves_proves":"","dat_ceh_otpr":"","dat_st_otpr":"",
    "dat_st_nazn":"","dat_ceh_nazn":"","usr_ceh_otpr":"",
    "usr_st_otpr":"","usr_st_nazn":"","usr_ceh_nazn":"",
    "num_doc":1
  }'
```

## DELETE /vagn/delete/:id
- Param `id`: string (num_doc)
- Returns: delete count

```bash
curl -X DELETE "$HOST/vagn/delete/1" -H "Authorization: Bearer $TOKEN"
```
