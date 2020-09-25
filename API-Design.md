This page contains information on the API design

### `GET /locations`

```ts
{
  "locations": [
    {
      "name": "string",
      "id": "string",
      "last_delivery": "string(iso 8601) | null",
      "location": {
        "latitude": number,
        "longitude": number,
      },
    },
    {...},
    ...,
  ],
}
```

### `GET /locations/{id}/items?search=string`

```ts
{
  "items": [
    {
      "name": "string",
      "id": "string",
      "thumbnail": "string(url) | null",
      "amount": number,
    },
    ...,
  ],
}
```

### `GET /locations/{id}/items/{id}`

```ts
{
  "name": "string",
  "id": "string",
  "thumbnail": "string(url) | null",
  "nutritional_facts": "string(url) | null",
  "amount": number,
}
```

### `GET /items?search=string`

```ts
{
  "items": [
    {
      "name": "string",
      "id": "string",
      "thumbnail": "string(url) | null",
    },
    ...,
  ],
}
```

### `GET /items/{id}`

```ts
{
  "name": "string",
  "id": "string",
  "thumbnail": "string(url) | null",
  "nutritional_facts": "string(url) | null",
  "amounts": {
    "string(id)": number | null,
  },
}
```
