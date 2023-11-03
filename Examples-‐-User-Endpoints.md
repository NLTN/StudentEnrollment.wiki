## Register a new account

**Request**
```bash
curl --location 'http://localhost:5000/api/register' \
--header 'Content-Type: application/json' \
--data '{
    "id": 2,
    "username": "nathan",
    "password": "1234",
    "first_name": "Nathan",
    "last_name": "Nguyen",
    "roles": ["Student", "Instructor", "Registrar" ]
}'
```

**Response**
```json
{
    "message": "User registration successful"
}
```

## Login
**Request**
```bash
curl --location 'https://449gateway.learncs.io/api/login' \
--header 'Content-Type: application/json' \
--data '{
    "username": "nathan",
    "password": "1234"
}'
```

**Response**
```json
{
    "access_token": "eyJhbGciOiJSUzI1NiIsImtpZCI6ImFjY2Vzcy10b2tlbi1rZXkifQ.eyJhdWQiOiJrcmFrZW5kLmxvY2FsLmdkIiwiZXhwIjoxNjk4OTcxMDIzLCJmaXJzdF9uYW1lIjoiTmF0aGFuIiwiaXNzIjoiYXV0aC5sb2NhbC5nZCIsImp0aSI6IjIiLCJsYXN0X25hbWUiOiJOZ3V5ZW4iLCJyb2xlcyI6WyJTdHVkZW50IiwiSW5zdHJ1Y3RvciIsIlJlZ2lzdHJhIl0sInN1YiI6Im5hdGhhbiJ9.a3dYEi4sdD0v5wIQIdnfD2ta0NllyYnCeIJ5VXdjONWM86XY1GL8RbQKw8KIXcnKIX2WLu2vsOXN7c7hmjSjlJAmoIpN3BdMKklFGkd7a7KfSn8GsolTpr66-8w6YuiGZjB4ZrD8ZTUDV25WE1HGBjl3xbj4vyM7xZ-Mc_1in2FVJUz1p9ZO2T_6eqwELHaT6I9SIz4u1sFP3pwtbO85nTl-o4PiLuTAAWYtlnXC2bseyXqRgUv-_3q77eyQeUEgEUx7sBkrmUoAaXe1KXTJewMgWBP-VeD9U0RsLhgwzO-GM90vr6zPJ7s83xGqAqw1DtHGXQDRqRm_2QAaZTX1aw",
    "exp": 1698971023,
    "refresh_token": "eyJhbGciOiJSUzI1NiIsImtpZCI6ImFjY2Vzcy10b2tlbi1rZXkifQ.eyJhdWQiOiJrcmFrZW5kLmxvY2FsLmdkIiwiZXhwIjoxNjk4OTcxMDIzLCJmaXJzdF9uYW1lIjoiTmF0aGFuIiwiaXNzIjoiYXV0aC5sb2NhbC5nZCIsImp0aSI6IjIiLCJsYXN0X25hbWUiOiJOZ3V5ZW4iLCJyb2xlcyI6WyJTdHVkZW50IiwiSW5zdHJ1Y3RvciIsIlJlZ2lzdHJhIl0sInN1YiI6Im5hdGhhbiJ9.a3dYEi4sdD0v5wIQIdnfD2ta0NllyYnCeIJ5VXdjONWM86XY1GL8RbQKw8KIXcnKIX2WLu2vsOXN7c7hmjSjlJAmoIpN3BdMKklFGkd7a7KfSn8GsolTpr66-8w6YuiGZjB4ZrD8ZTUDV25WE1HGBjl3xbj4vyM7xZ-Mc_1in2FVJUz1p9ZO2T_6eqwELHaT6I9SIz4u1sFP3pwtbO85nTl-o4PiLuTAAWYtlnXC2bseyXqRgUv-_3q77eyQeUEgEUx7sBkrmUoAaXe1KXTJewMgWBP-VeD9U0RsLhgwzO-GM90vr6zPJ7s83xGqAqw1DtHGXQDRqRm_2QAaZTX1aw"
}
```