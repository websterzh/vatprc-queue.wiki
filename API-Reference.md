# Endpoints


***

### `GET /v1/{airport}/queue`

This endpoint gets the current queue for `airport`.

#### Example Response 

```json
{
  "data": [
    {
      "status": 3,
      "cid": "10000001",
      "extra": {
        "callsign": "CCA999",
        "departure": "ZBAA",
        "arrival": "ZSSS"
      }
    },
    {
      "status": 4,
      "cid": "10000002",
      "extra": null
    }
  ]
}
```

***

### `GET /v1/{airport}/ws`

This endpoint gets a WebSocket connection regularly returning the queue for `airport`.

Note: Sending data to the server in the WebSocket will close the connection.

***


***

### `PATCH /v1/{airport}/status`

This endpoint updates status for an aircraft in the queue for `airport`

#### Parameters
- `cid: string` CID for the target aircraft
- `status: int` an ID corresponding to the new status

#### Example Request

```json
{
    "cid": "10000001",
    "status": 0
}
```

***

### `PATCH /v1/{airport}/order`

This endpoint updates order for an aircraft in the queue for `airport`

#### Parameters
- `cid: string` CID for the target aircraft
- `before: string` CID to place the target right before the specific aircraft 
  - if set to `"-1"`, the aircraft will be placed right after the last aircraft with the same status number

#### Example Request

```json
{
    "cid": "10000001",
    "before": "-1"
}
```

***
