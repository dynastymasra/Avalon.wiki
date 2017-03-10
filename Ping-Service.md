#Ping Service

This used for ping check running service still run or have problem in service.

##Endpoint and Header 

Ping have two endpoint **GET** `/v1/ping` or **HEAD** `/v1/ping`, if use **HEAD** this endpoint no return response body only status code `200`, Use **GET** will return response body and status code `200`

```json
{
  "status": "success"
}
```

For request this enpoint must include header

```json
Content-Type: application/json
```