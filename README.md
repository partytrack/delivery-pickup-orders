# Delivery & Pickup Orders API Reference

## Order Pushing

An automated process on a client's local Party Track server can upload orders due for shipment. Any new or changed orders that are being delivered or picked up within a certain number of days will have their details pushed up to the external web service.

Details:

```
Host:                   https://<website>
Method/Endpoint:        POST /api/v1/add-order
Required Headers:       Authorization: Apikey <yourapikey>
                        Content-Type: application/json
Request Body:           JSON
Success Status Code:    200
Returns:                JSON
```

Request fields:

```
service_orders                 [Array] List of orders
    order_number                   [String] Order number (max length 10)
    account_name                   [String] Account name (max length 25)
    service_type                   [String] Type "delivery" or "pickup"
    description                    [String] Order special instructions (max length 1000)
    delivery_date                  [String] Scheduled date (MM/DD/YYYY)
    delivery_time_window_start     [String] Start time (HH:MM AMPM)
    delivery_time_window_end       [String] End time (HH:MM AMPM)
    amount                         [Number] Order total
    delivery_charge                [Number] Order delivery charge
    customer                       [Object] Customer info
        name                           [String] Customer name (max length 45)
        location                       [String] Ship location name (max length 35)
        address1                       [String] Address line 1 (max length 35)
        address2                       [String] Address line 2 (max length 35)
        city                           [String] City (max length 20)
        state                          [String] State (max length 15)
        zip                            [String] Zip code (max length 10)
        phone1                         [String] Customer contact (max length 16)
        phone2                         [String] Ship contact (max length 16)
        email                          [String] Customer e-mail (max length 50)
        customer_id                    [String] Customer unique ID (max length 10)
    items                          [Array] Order items
        sku_number                     [String] Unique ID for the item (max length 15)
        serial_number                  [String] Unused/null
        description                    [String] Item description (max length 65)
        quantity                       [Number] Quantity
        price                          [Number] Unit price
        line_sequence                  [Number] Sequencing number
        location                       [String] Item location
    additional_fields              [Object] Additional info
        rev                            [String] Order revision number (max length 5)
```

Example request:

```
POST https://<website>/api/v1/add-order

{"service_orders": [
    {
        "order_number": "D803",
        "account_name": "demo",
        "service_type": "delivery",
        "description": "Deliver at back gate",
        "delivery_date": "01/01/2027",
        "delivery_time_window_start": "09:00 AM",
        "delivery_time_window_end": "10:00 AM",
        "amount": 0.0,
        "delivery_charge": 0.0,
        "customer": {
            "name": "Demo Business",
            "address1": "1422 Maple Valley Road",
            "address2": "",
            "city": "Denver",
            "state": "CO",
            "zip": "80202",
            "phone1": "9719945255",
            "phone2": "",
            "email": "support@partytrack.com",
            "customer_id": "6"
        },
        "items": [
            {
                "sku_number": "REDT",
                "serial_number": null,
                "description": "Red T",
                "quantity": 115,
                "price": 0.0,
                "line_sequence": 1,
                "location": ""
            },
            {
                "sku_number": "FTN3",
                "serial_number": null,
                "description": "Champagne Fountain: 3 Gal.",
                "quantity": 1,
                "price": 0.0,
                "line_sequence": 2,
                "location": ""
            }
        ],
        "additional_fields": {
            "rev": "6"
        }
    }
]}
```

Example successful response:

```
Status: 200 (OK)
{
    "success": true,
    "note": "Orders created with errors",
    "data": {
        "successful": 2,
        "failed": 1,
        "failed_orders": [
            {"order_number": "100"}
        ]
    }
}
```

Example failed response:

```
Status: 400 (BadRequest)
{
    "success": false,
    "note": "Missing 'delivery_date'"
}
```
