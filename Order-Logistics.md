## API for Order Logistics

**Orders to Process**

API: `v1/orders?order_status=[cancelled/completed/paid_and_actioned]`

Fields:
- Order ID: `id` 
- Client Name: `customer.name` Customer object
- Action Type: not done
- Time Since Trigger: `order_date` timestamp (format careof FE side)
- Payment Date: `paid_time` (still to confirm)
- Apple Confirm Attachment: `apple_confirm_attachment` boolean
- Employee Name: `staff.first_name staff.last_name` Staff object

**Order General Status**

API: `v1/orders/{order_id}`

Order General Status Fields:
- Apple Invoice: `apple_invoice_req_id` <--- value is and id equivalent to a `requirement_values` table record
	- You can retrieve and match the value to the id in api: `v1/orders/requirements`
	- `apple_invoice_req_id` = `data.requirement_values[0].id` (record with `name=Apple Invoice`)
- KFE Invoice: `kfe_invoice_req_id` <--- similar to `apple_invoice_req_id` (record with `name=KFE Invoice`)
- Call: `call_completed` <--- boolean type: If value is 1 -> `Completed` else `Not Done`
- Automatic Email: based on fields `thumbs_up`,  `thumbs_down`, `comments`
	- If `thumbs_up=1` -> Display thumbs up icon
	- If `thumbs_down=1` => Display thumbs down icon
	- If `comments` has value -> append to the right of the icon
 
Response: 
```json
{
    "data": [
        {
            "id": 1,
            "name": "Apple Invoice",
            "code": "apple-invoice",
            "status": 1,
            "is_auto": 0,
            "requirement_values": [
                {
                    "id": 1,
                    "requirement_id": 1,
                    "name": "Arrived at Taishan",
                    "code": "arrived-at-taishan",
                    "sequence_no": 1,
                    "status": 1
                }
                ...
            ]
        },
        ...
    ]
}
```

**Details**



