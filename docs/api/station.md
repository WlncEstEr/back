# Station API

Base path: `/station`

All endpoints require authorization.

## GET /station
- Returns: `stationInside[]`

```bash
curl "$HOST/station" -H "Authorization: Bearer $TOKEN"
```

## POST /station/create
- Body: `CreateStationDto`
- Returns: created `stationInside`

```bash
curl -X POST "$HOST/station/create" \
  -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{"station_inside_code":1001,"station_inside_name":"Station A"}'
```

## DELETE /station/delete/:id
- Param `id`: number (station_inside_code)
- Returns: deleted `stationInside`

```bash
curl -X DELETE "$HOST/station/delete/1001" -H "Authorization: Bearer $TOKEN"
```
