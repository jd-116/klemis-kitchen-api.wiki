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

### `GET /locations/{id}/products?search=string`

```ts
{
  "products": [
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

### `GET /locations/{id}/products/{id}`

```ts
{
  "name": "string",
  "id": "string",
  "thumbnail": "string(url) | null",
  "nutritional_facts": "string(url) | null",
  "amount": number,
}
```

### `GET /products?search=string`

```ts
{
  "products": [
    {
      "name": "string",
      "id": "string",
      "thumbnail": "string(url) | null",
      "nutritional_facts": "string(url) | null",
    },
    ...,
  ],
}
```

### `GET /products/{id}`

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

### `POST /product-metadata`

```ts
{
  "id": "string",
  "names": [ "string" ],
  "nutrition": "string(url) | null",
  "thumbnail": "string(url) | null",
}
```

### `PATCH /product-metadata/{id}`

This route includes new values for the modifiable fields (`"id"` and `"names"` are read-only).

```ts
{
  "nutrition": "string(url) | null",
  "thumbnail": "string(url) | null",
}
```
