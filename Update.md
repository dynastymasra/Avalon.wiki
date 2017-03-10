#Update Channel

This is sample endpoint for update order data in **Avalon**

##Endpint and Header

Endpoint update channel **PUT** `/v1/orders/{id}`, if success return status code `200`.

For update order in avalon must send header like this below

```json
Content-Type: application/json
```

###Update Order

Example request body for update order

```json
{
      "shop_id": "90dc5765-890f-4cbb-a1df-c4292d5a5c05",
      "customer_id": "9e8fc134-b1fe-4bce-8405-ec941816257d",
      "order_status": "FINALIZE",
      "products": [
        "19e389b4-ea14-44d6-ae48-e44dde50dd9",
        "a11f2490-7fbe-41f7-b6a9-ae71bc5b611b",
        "2503115d-f689-4eb8-83d8-4236cb29c4f0",
        "f278360d-2899-4dd0-b16d-9ffb0d543682"
      ]
}
```

Response **Body** if success

```json
{
  "status": "success",
  "data": {
    "id": "af067057-2dd0-4306-a46c-951858055d5d",
    "shop_id": "90dc5765-890f-4cbb-a1df-c4292d5a5c05",
    "customer_id": "9e8fc134-b1fe-4bce-8405-ec941816257d",
    "order_status": "FINALIZE",
    "products": [
      "19e389b4-ea14-44d6-ae48-e44dde50dd9",
      "a11f2490-7fbe-41f7-b6a9-ae71bc5b611b",
      "2503115d-f689-4eb8-83d8-4236cb29c4f0",
      "f278360d-2899-4dd0-b16d-9ffb0d543682"
    ],
    "created_at": "0001-01-01T00:00:00Z",
    "updated_at": "2017-03-10T10:51:10.414288354Z"
  }
}
```
