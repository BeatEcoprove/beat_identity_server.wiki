# Attach Profile Endpoint

## `POST /api/v2/auth/profile`

Attach a profile to the `created account`, with an **access token**, this will return an `profile id` that can be used to create an profile on the **API Core**, thus attaching it to the `chosen account`. 

- Grant Type:
	(`main profile` 0, `sub profile` 1)

### Authentication
- Required: **Yes**.
  

After obtaining the `profile id` it expires in **15 min**. In order to renew is needed to generate a new **one**.
### Example Request

```bash
http post :3000/api/v2/auth/sign-up email=example@ipvc.pt password=password role:=0
```

**Request Body**

```json
{
    "grant_type": "integer, require",
}
```

**Responses**

- `201 CREATED`
```json
{
    "profile_id": "a24b3cd6-554c-4398-86ad-acb04522d102"
}
````

**Common Errors**

| Status Code | Error Message                                | Description                                                            |
| ----------- | -------------------------------------------- | ---------------------------------------------------------------------- |
| `400`       | `Invalid parameters`                         | One or more request parameters are invalid.                            |
| `404`       | `User not found`                             | If user with the access token provided does not exists or is not valid |
| `404`       | `Grant Type not found`                       | If grant type provided does not exists or is wrong                     |
| `500`       | `Server failed to provide an valid response` | If the server can't provide an valid response.                         |

**Notes**
- Response times may vary based on server load.