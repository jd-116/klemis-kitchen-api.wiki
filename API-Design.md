This page contains information on the API design

### `GET /locations`

#### Response

```ts
{
  "locations": [
    {
      "name": "string",
      "id": "string",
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

#### Response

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

#### Response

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

#### Response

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

#### Response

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

### `PATCH /products/{id}`

#### Request

This route includes new values for the modifiable fields (`"id"` and `"names"` are read-only).

```ts
{
  "nutrition?": "string(url) | null",
  "thumbnail?": "string(url) | null",
}
```

### `GET /products`

#### Response

```ts
{
  "product_metadata": [
    {
      "name": "string",
      "id": "string",
      "nutrition": "string(url) | null",
      "thumbnail": "string(url) | null",
    },
    ...,
  ],
}
```

### `GET /announcements`

#### Response

```ts
{
  "announcements": [
    {
      "id": "string",
      "title": "string",
      "body": "string",
      "timestamp": "string",
    },
    ...,
  ],
}
```

### `POST /announcements`

#### Request

```ts
{
  "id": "string",
  "title": "string",
  "body": "string",
  "timestamp": "string",
}
```

### `PATCH /announcements/{id}`

#### Request

```ts
{
  "title?": "string | null",
  "body?": "string | null",
}
```

### `DELETE /announcements/{id}`

### `GET /memberships`

#### Response

```ts
{
  "memberships": [
    {
      "username": "string",
      "admin_access": bool,
    },
    ...,
  ],
}
```

### `GET /memberships/{username}`

#### Response

```ts
{
  "username": "string",
  "admin_access": bool,
}
```

### `POST /memberships`

#### Request

```ts
{
  "username": "string",
  "admin_access": bool,
}
```

### `DELETE /memberships/{username}`

### `PATCH /memberships/{username}`

#### Request

```ts
{
  "username?": "string",
  "admin_access?": bool,
}
```

### `POST /upload`

#### Request

The request body is a multi-part form data:

```ts
file: <file binary data>
```

#### Response

```ts
{
  "url": "string"
}
```

### `GET /auth/login?redirect_uri=string`

The login route redirects to the GT Single Sign-On service and authenticates via CAS. After the user signs in, they are redirected back to whatever URL they originally gave in the `redirect_uri` query parameter, with the addition that `?code=XXXX` is added to the URI (which is used during token exchange). This imitates the OAuth 2 Authorization Code grant flow, although it doesn't exactly conform to the spec.

### `POST /auth/token-exchange`

#### Request

```
<auth_code_from_login>
```

#### Response

```ts
{
  "token": "string",
  "session": {
    "username": "string",
    "first_name": "string",
    "last_name": "string",
    "issued_at": "string(rfc 3339)",
    "expires_after?": number
  },
  "permissions": {
    "admin_access": boolean
  }
}
```
