## Enabled / disable auto enrollment

**Request**
```bash
curl --location --request PUT 'https://449gateway.learncs.io/api/auto-enrollment/' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer eyJhbGciOiJSUzI1NiIsImtpZCI6ImFjY2Vzcy10b2tlbi1rZXkifQ.eyJhdWQiOiJrcmFrZW5kLmxvY2FsLmdkIiwiZXhwIjoxNjk4OTcxMDIzLCJmaXJzdF9uYW1lIjoiTmF0aGFuIiwiaXNzIjoiYXV0aC5sb2NhbC5nZCIsImp0aSI6IjIiLCJsYXN0X25hbWUiOiJOZ3V5ZW4iLCJyb2xlcyI6WyJTdHVkZW50IiwiSW5zdHJ1Y3RvciIsIlJlZ2lzdHJhIl0sInN1YiI6Im5hdGhhbiJ9.a3dYEi4sdD0v5wIQIdnfD2ta0NllyYnCeIJ5VXdjONWM86XY1GL8RbQKw8KIXcnKIX2WLu2vsOXN7c7hmjSjlJAmoIpN3BdMKklFGkd7a7KfSn8GsolTpr66-8w6YuiGZjB4ZrD8ZTUDV25WE1HGBjl3xbj4vyM7xZ-Mc_1in2FVJUz1p9ZO2T_6eqwELHaT6I9SIz4u1sFP3pwtbO85nTl-o4PiLuTAAWYtlnXC2bseyXqRgUv-_3q77eyQeUEgEUx7sBkrmUoAaXe1KXTJewMgWBP-VeD9U0RsLhgwzO-GM90vr6zPJ7s83xGqAqw1DtHGXQDRqRm_2QAaZTX1aw' \
--data '{
    "enabled": true
}'
```

**Response**
```json
{
    "enabled": true
}
```