## `GET /api/v2/auth/token`

Validate the provided `token` and returns **success** or **failed** weather the token was signed by the `public key`.

### Authentication
- Required: **Yes**.


The token must be provided on `Authorization: Bearer $<access-token>`
### Example Request

```bash
http post :3000/api/v2/auth/token "Authorization: Bearer <access-token>"
```

**Request Body**

```json
Authorization: Bearer <access-token>
```

**Responses**

- `200 OK`
```json
{
	"user_id": "4eadc02b-f3c2-415f-99cd-21060443dc22",
	"email": "jorgecoutinho@ipvc.pt",
	"profile_id": "dac26f1f-99ab-4767-8733-2e8927594f55",
	"profile_ids": [
		"a70aa9a0-24db-4072-9e60-78ea4c3f3622",
		"56acee7d-a7a6-43f6-8685-f8382dc85599",
		"bc2d8b7a-3391-4a93-bd4f-19370a5a5f6c",
		"a24b3cd6-554c-4398-86ad-acb04522d102",
		"5ebddb20-d29b-4ef2-b977-763e29f7d73a"
	],
	"role": "client"
}
````

**Common Errors**

| Status Code | Error Message                                | Description                                        |
| ----------- | -------------------------------------------- | -------------------------------------------------- |
| `401`       | `Invalid Token`                              | The user provided an invalid token.                |
| `403`       | `Don't have access to this resource`         | Thew user cannot access to the content.            |
| `500`       | `Server failed to provide an valid response` | If the server can't provide an valid response.     |

**Notes**
- Response times may vary based on server load.
