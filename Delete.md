#Delete Order

This endpoint for delete order in **Avalon** with order id

##Endpoint and Header

Delete channel endpoint use **DELETE** `/v1/orders/{id}`, if success will return status code `200` and response body

```json
{
  "status": "success"
}
```

For request this enpoint must include header

```json
Content-Type: application/json
X-Consumer-ID: <shop_id>
```
