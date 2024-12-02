## `POST /api/v2/auth/reset-password`

After reviving an email with the code, this endpoint will allow the user to reset his **password**.

### Authentication
- Required: **No**.

> The Email Sender is not implemented on this micro service, so it will not be sent any email only will be pushed an event to the broker with the event of a email.

### Example Request

```bash
http post :3000/api/v2/auth/reset-password
```

**Request Body**

```json
{
	"email": "example@ipvc.pt",
	"password": "Password2",
	"code": "6a7e-OKR"
}
```

**Responses**

- `200 OK`
```json
{
	"message": "The password was changed with success."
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