# Sign Up Endpoint

## `POST /api/v2/auth/sign-up`

Register an access key to obtain a `profileId`, which allows you to create a profile on the platform.

- Roles:
	(`client` 0, `organization` 1)

### Authentication
- Required: **No**.

### Example Request

```bash
http post :3000/api/v2/auth/sign-up email=example@ipvc.pt password=password role:=0
```

**Request Body**

```json
{
    "email": "string, required",
    "password": "string, required",
    "role": "integer, require",
}
```

**Responses**

- `201 CREATED`
```json
{
    "access_token": "eyJhbGciOiJSUzI1NiIsImtpZCI6IjQ5MjRhNmExZWVkOTNjZWE3YzY3NjliYTE3NDExM2U2NmMzOTgxNGYwOGYwOGIwYmNmMWYxYjk5NDlhMGE5MTEiLCJ0eXAiOiJKV1QifQ.eyJpc3MiOiJCZWF0Iiwic3ViIjoiZDkyNzIyYjgtMzAyNi00MWFjLTkwMzktMzBiN2M5YWM4Y2JmIiwiYXVkIjpbIkJlYXQiXSwiZXhwIjoxNzMxNjI1Mzc2LCJpYXQiOjE3MzE2MjQ3NzYsImp0aSI6IjlhMjQ0NzE2LTZkNTctNDFjMi1iYThhLTA2NmFlYmFiNWIzNiIsImVtYWlsIjoiZGlvZ29hc3N1bmNhb0BpcHZjLnB0Iiwicm9sZSI6ImNsaWVudCIsInByb2ZpbGVJZCI6IjYwMjYxZjhmLTFhOTEtNDE4NC1hZTgwLTRkODQzMThlOTE1MCIsInByb2ZpbGVJZHMiOltdfQ.d3Tr-zr9JkI7fx8G6FwACIVHtMES6Z_c1zhfDZ-a6PvMgqxok7ntGZauhTQE59AeAb4Isex-DqzAkfvWLYqva_mt-6wJoyNWQcrD5C6R3YjFgNsH9B-wjKGY7n_M9bjUlnL0DeIp7JGKJ9lSfvj2oSmaWQjsHizk3ZIuyTed4OELKDXz0VjxsZAzsLcTiq3ac970qPGatTas0egaO3W-MAzHYINR-IkZBG4DKKklp4N-Slo_p6Yhwt8hAzRTvAtwmZAdVViRjYu_bzOuKbHrPXk3kZJoRS0a3a-8V_jXmjKOPAMXtn6JAOW81Bl90bLfALAuukSJeG9t9ilOD0UyLQ",
    "access_token_exp": 1731625376,
    "details": {
        "email": "some-email@ipvc.pt",
        "profile_id": "60261f8f-1a91-4184-ae80-4d84318e9150",
        "profile_ids": [],
        "role": "client",
        "user_id": "d92722b8-3026-41ac-9039-30b7c9ac8cbf"
    },
    "refresh_token": "eyJhbGciOiJSUzI1NiIsImtpZCI6IjQ5MjRhNmExZWVkOTNjZWE3YzY3NjliYTE3NDExM2U2NmMzOTgxNGYwOGYwOGIwYmNmMWYxYjk5NDlhMGE5MTEiLCJ0eXAiOiJKV1QifQ.eyJpc3MiOiJCZWF0Iiwic3ViIjoiZDkyNzIyYjgtMzAyNi00MWFjLTkwMzktMzBiN2M5YWM4Y2JmIiwiYXVkIjpbIkJlYXQiXSwiZXhwIjoxNzQxOTkyNzc2LCJpYXQiOjE3MzE2MjQ3NzYsImp0aSI6IjYwZmYwNDA0LWM2ZmYtNDgzZC05NWIwLTU4ZTAwM2M1ODkxMSIsImVtYWlsIjoiZGlvZ29hc3N1bmNhb0BpcHZjLnB0Iiwicm9sZSI6ImNsaWVudCIsInByb2ZpbGVJZCI6IjYwMjYxZjhmLTFhOTEtNDE4NC1hZTgwLTRkODQzMThlOTE1MCIsInByb2ZpbGVJZHMiOltdfQ.i8xXqsuWE1W6BO_lFU59rowhQMLuC8AIl1uO7HavBUo9UDtEwcMIc1H1JkqvctAyZAFDA3Du3sU8SBZoMA9TdlBMLpFgPMqPfGZqMsGtey8BzgBCrGcmR-2leOzO4kg_C3GTxg1rnRLqcunBV5CTJT2ZCeNVy7Wl2jtSqnpQacpZZbsff7tn3K_ninZYXpbViGy7OICfs0WWqA2F2dBvF-NZ3XuCymoRa4tTVqvDS9aMfBXrT_yRZfh6TnhL91WBtvKXumqTW5h8uF74r8CzPvnJfJ-NLYsG9704JD04hGtMg2SxsMz8Gh4Mb-aoQvjAW6uC8tybNIKYFWVPmfW8nA",
    "refresh_token_exp": 1741992776
}
````

**Common Errors**

| Status Code | Error Message                                | Description                                                             |
| ----------- | -------------------------------------------- | ----------------------------------------------------------------------- |
| `400`       | `Invalid parameters`                         | One or more request parameters are invalid.                             |
| `404`       | `Role not found`                             | If the server can't find the specified Role                             |
| `409`       | `Invalid Password`<br>`Email already used`   | If some information provided is invalid or already used by another user |
| `500`       | `Server failed to provide an valid response` | If the server can't provide an valid response.                          |

**Notes**
- Response times may vary based on server load.
