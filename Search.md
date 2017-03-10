#Searh Order

This example for search order in avalon by order status.

##Endpoint and Header

Get order endpoint for requested **GET** `/v1/orders/search/{order_status}` if success return status code `200`


For get order in avalon must send header like this below

```json
Content-Type: application/json
```

###Search Order

if success will return status code `200` and response body like

```json
{
  "status": "success",
  "data": [
    {
      "id": "af067057-2dd0-4306-a46c-951858055d5d",
      "shop_id": "90dc5765-890f-4cbb-a1df-c4292d5a5c05",
      "customer_id": "9e8fc134-b1fe-4bce-8405-ec941816257d",
      "order_status": "NEW",
      "products": [
        "19e389b4-ea14-44d6-ae48-e44dde50dd9",
        "a11f2490-7fbe-41f7-b6a9-ae71bc5b611b",
        "2503115d-f689-4eb8-83d8-4236cb29c4f0",
        "f278360d-2899-4dd0-b16d-9ffb0d543682",
        "f278360d-2899-4dd0-b16d-9ffb0d543682"
      ],
      "created_at": "2017-03-10T07:55:24.914052Z",
      "updated_at": "2017-03-10T07:55:24.914052Z"
    },
    {
      "id": "e251f650-4307-4481-abf0-bea63774f76d",
      "shop_id": "90dc5765-890f-4cbb-a1df-c4292d5a5c05",
      "customer_id": "9e8fc134-b1fe-4bce-8405-ec941816257d",
      "order_status": "NEW",
      "products": [
        "19e389b4-ea14-44d6-ae48-e44dde50dd9",
        "a11f2490-7fbe-41f7-b6a9-ae71bc5b611b",
        "2503115d-f689-4eb8-83d8-4236cb29c4f0",
        "f278360d-2899-4dd0-b16d-9ffb0d543682",
        "f278360d-2899-4dd0-b16d-9ffb0d543682"
      ],
      "created_at": "2017-03-10T07:55:25.341447Z",
      "updated_at": "2017-03-10T07:55:25.341447Z"
    }]
}
```