#Create Order

This is sample endpoint for create new order in **Avalon**.

##Endpoint and Header

Endpoint create new channel **POST** `/v1/orders` if success return status code `201`, Field request body in avalon:

For create new order in avalon must send header like this below

```json
Content-Type: application/json
```

###Create New Channel

Example request **Body** for create new order

```json
{
	"shop_id": "90dc5765-890f-4cbb-a1df-c4292d5a5c05",
	"customer_id": "9e8fc134-b1fe-4bce-8405-ec941816257d",
	"products": ["19e389b4-ea14-44d6-ae48-e44dde50dd9", "a11f2490-7fbe-41f7-b6a9-ae71bc5b611b", "2503115d-f689-4eb8-83d8-4236cb29c4f0", "f278360d-2899-4dd0-b16d-9ffb0d543682", "f278360d-2899-4dd0-b16d-9ffb0d543682"]
}
```

Response **Body** if success

```json
{
  "status": "success",
  "data": {
    "id": "000c7da1-6181-4613-9ed0-09f1e6829f1c",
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
    "created_at": "2017-03-10T10:42:08.03670327Z",
    "updated_at": "2017-03-10T10:42:08.03670327Z"
  }
}
```
