## `POST /api/v2/auth/login`

Gives the `access token` and `refresh token` that is needed to interact with the platform. Also, checks and returns all profiles available, that enable the user to perform actions under an profile label.

- Roles:
	(`client` 0, `organization` 1)

### Authentication
- Required: **No**.

### Example Request

```bash
http post :3000/api/v2/auth/login email=example@ipvc.pt password=password
```

**Request Body**

```json
{
    "email": "string, required",
    "password": "string, required",
}
```

**Responses**

- `200 OK`
```json
{
    "AccessToken": "eyJhbGciOiJSUzI1NiIsImtpZCI6ImViYzdhZTIwMjY4YzBhMjAyMzU0OGZkMGQ2MjBkN2Y4MzA2NzA0Y2JiN2U4ZWJjOWRkMTRkMzY1NjNkMjNiZTAiLCJ0eXAiOiJKV1QifQ.eyJpc3MiOiJCZWF0Iiwic3ViIjoiZWUxOTYyMTQtNGI1Ny00NGI4LWJkYzUtMzgyOTczYTUxNTdhIiwiYXVkIjpbIkJlYXQiXSwiZXhwIjoxNzMxNDUzNDA3LCJpYXQiOjE3MzE0NTI4MDcsImp0aSI6IjJiOWU2OGY0LWQ5NTgtNDZiNi04YmNmLThhMGVjY2MyOGQ3MCIsImVtYWlsIjoiZGlvZ29hc3N1bmNhb0BpcHZjLnB0Iiwicm9sZSI6ImNsaWVudCIsInByb2ZpbGVJZCI6ImY3ZjlmMGYzLTY0ZTYtNGZiMi04MWU2LTJmNGUyZjdmMmNhZCIsInByb2ZpbGVJZHMiOltdfQ.FYiJlbP_q5Hc-9SvmQHradE-PjVtj-4x74KJGDH7D2WHpZT_ocSNYBTDbjs_i5JL3VELsSOYUTiT2mesbIyB_lXMPcTJWD1s42wDOTuvPdAu60aDxeUmIxuOzcOxMdDNLVrOKPCwWEJNSK8yA8cRfYDIsnq-GkIg4u39r1lZi7E33gLvksV4vqWZe-z1I_h7rAxkaxR2E15LjrbfzfzY26MuI4ICGXES-f_cfiLAJlNMq4EY21_ondLY3iNQZvKjtwLfxLvf9L7rWw3hVbwMAQbA6lX-vtvbnOjSWLK6mEtCJ0k9A0wCGsjU7zlzRrmwHagTUrpgadGGAJYMpVsf0A",
    "AccessTokenExpiration": 1731453407,
    "Details": {
        "Email": "example@ipvc.pt",
        "ProfileId": "f7f9f0f3-64e6-4fb2-81e6-2f4e2f7f2cad",
        "ProfileIds": [],
        "Role": "client",
        "UserId": "ee196214-4b57-44b8-bdc5-382973a5157a"
    },
    "RefreshToken": "eyJhbGciOiJSUzI1NiIsImtpZCI6ImViYzdhZTIwMjY4YzBhMjAyMzU0OGZkMGQ2MjBkN2Y4MzA2NzA0Y2JiN2U4ZWJjOWRkMTRkMzY1NjNkMjNiZTAiLCJ0eXAiOiJKV1QifQ.eyJpc3MiOiJCZWF0Iiwic3ViIjoiZWUxOTYyMTQtNGI1Ny00NGI4LWJkYzUtMzgyOTczYTUxNTdhIiwiYXVkIjpbIkJlYXQiXSwiZXhwIjoxNzQxODIwODA3LCJpYXQiOjE3MzE0NTI4MDcsImp0aSI6ImY0NGYxYzc5LWM3MTQtNDZjYy05YWIzLTMxNjZhNzJhNjJhYSIsImVtYWlsIjoiZGlvZ29hc3N1bmNhb0BpcHZjLnB0Iiwicm9sZSI6ImNsaWVudCIsInByb2ZpbGVJZCI6ImY3ZjlmMGYzLTY0ZTYtNGZiMi04MWU2LTJmNGUyZjdmMmNhZCIsInByb2ZpbGVJZHMiOltdfQ.UY_C0pljZnOEFjGYBsVtIEeZP6Ivx7ZIkGN3zEkRTAKH_eMQOU5gqsOzFMscHzWD-TtVN7dNMcLRa_ndnIrajJiJ8DIPvoIJNsolP1PD9P0tZh6aPpn5Ova9kg2Z7Xz5jOD4OhSTFxy7hFZjbTNHQyhoD_WPNTq5QUuqZgXa8XbIncsmFxFJ6Fh5htZXpOZGOqcWojJ1nMp9j4HnE557z-u2ruWSlsM52KW9PeSgbhqoY2EUVxIWlKKn3v6oOOgUYxrSf5hmIDR_n6_MAC7iiuxLveePIOX_7r0UewcV9jTZg1jYM4INpsHQSLiTbYoSSDy1zkXwHF9O6U26-IrbzQ",
    "RefreshTokenExpiration": 1741820807
}
````

**Common Errors**

| Status Code | Error Message                                | Description                                    |
| ----------- | -------------------------------------------- | ----------------------------------------------------------------------- |
| `400`       | `Invalid parameters`                         | One or more request parameters are invalid.    |
| `401`       | `Authentication Failed`                      | If the credentials are wrong or don't exists.  |
| `500`       | `Server failed to provide an valid response` | If the server can't provide an valid response. |

**Notes**
- Response times may vary based on server load.
