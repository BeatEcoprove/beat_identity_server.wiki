## `POST /api/v2/auth/forgot-password`

On `forgot password` endpoint, the user must supply his email, then it will be sent an email containing an **code** that will be used to provide a new password.

### Authentication
- Required: **No**.

> The Email Sender is not implemented on this micro service, so it will not be sent any email only will be pushed an event to the broker with the event of a email.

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
	"message": "It was sent an email with the code to renew your password to your email"
}
````

**Common Errors**

| Status Code | Error Message                                | Description                                    |
| ----------- | -------------------------------------------- | ---------------------------------------------- |
| `401`       | `Invalid Token`                              | The user provided an invalid token.            |
| `403`       | `Don't have access to this resource`         | Thew user cannot access to the content.        |
| `500`       | `Server failed to provide an valid response` | If the server can't provide an valid response. |

**Notes**
- Response times may vary based on server load.