# Health

```python
health_api = client.health
```

## Class Name

`HealthApi`


# Get Health

```python
def get_health(self)
```

## Authentication

This endpoint requires [bearer](../../doc/auth/oauth-2-bearer-token.md)

## Response Type

**200**: Service is healthy

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`Response`](../../doc/models/response.md).

## Example Usage

```python
result = health_api.get_health()

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```

