Uses jsonrpcserver's built-in "serve" function.

```py
from jsonrpcserver import Result, Success, method, serve


@method
def ping() -> Result:
    """JSON-RPC method"""
    return Success("pong")


if __name__ == "__main__":
    serve()
```
