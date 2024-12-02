# Check Field Endpoint

## `GET /api/v2/check-field?email=<email>`

Checks if the email is not already registered on the platform.

### Authentication
- Required: No

### Query Parameters
| Parameter | Type   | Required | Description | Example             |
| --------- | ------ | -------- | ----------- | ------------------- |
| `email`   | string | Yes      | User email  | `example@gmail.com` |

### Example Request

```bash
curl -X GET "https://api.example.com/api/v2/check-field?email=example@gmail.com"
```

**Responses**

- `200 OK`
```json
{
  "message": "true"
}
````

**Common Errors**

| Status Code | Error Message                                | Description                                    |
| ----------- | -------------------------------------------- | ---------------------------------------------- |
| `409`       | `Invalid Email`                              | The provided email is invalid                  |
| `500`       | `Server failed to provide an valid response` | If the server can't provide an valid response. |

**Notes**
- Response times may vary based on server load.
