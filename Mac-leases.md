***

## Create
### Description
Create the new mac_lease.

### Request URL
http://*VNET_WEBAPI_HOST:PORT*/api/*VERSION*/mac_leases

### Method
POST

### Request Parameters
+ interface_uuid
  + *Required* **string** - The uuid of interface 
+ mac_address
  + *Required* **string** - The MAC address to lease.
+ uuid
  + *Optional* **string** - If omitted, the systemdefault is used.

### Example
    curl -s -X POST \
    --data-urlencode uuid=ml-t0xjyews \
    --data-urlencode interface_uuid=if-xy9tzrtv \
    --data-urlencode mac_address=08:00:27:10:03:01 \
    http://localhost:9090/api/1.0/mac_leases

### Response Elements
+ uuid
+ interface_id
+ ipv4_address
+ mac_address_id
+ created_at - The created date of the mac_lease.
+ updated_at - The updated date of the mac_lease.
+ deleted_at - The deleted date of the mac_lease.



## List
### Description
Get list of mac_lease.

### Request URL
http://*VNET_WEBAPI_HOST:PORT*/api/*VERSION*/mac_leases

### Method
GET

### Request Parameters
None

### Example
    curl -s -X GET \
    http://localhost:9090/api/1.0/mac_leases

### Response Elements
List of the mac_lease, the element is the following.

+ uuid
+ interface_id
+ ipv4_address
+ mac_address_id
+ created_at
+ updated_at
+ deleted_at



## Show
### Description
Get specified mac_lease details.

### Request URL
http://*VNET_WEBAPI_HOST:PORT*/api/*VERSION*/mac_leases/*UUID*

### Method
GET

### Request Parameters
+ *UUID*
  + *Required* **string** - The uuid of the mac_lease.

### Example
    curl -s -X GET \
    http://localhost:9090/api/1.0/mac_leases/ml-t0xjyews

### Response Elements
+ uuid
+ interface_id
+ ipv4_address
+ mac_address_id
+ created_at
+ updated_at
+ deleted_at



## Delete
### Description
Delete specified mac_lease.

### Request URL
http://*VNET_WEBAPI_HOST:PORT*/api/*VERSION*/mac_leases/*UUID*

### Method
DELETE

### Request Parameters
+ *UUID*
  + *Required* **string** - The uuid of the mac_lease to delete.

### Example
    curl -s -X DELETE \
    http://localhost:9090/api/1.0/mac_leases/ml-t0xjyews

### Response Elements
+ uuid - The uuid of the deleted mac_lease.



## Update
### Description
Update specified mac_lease.

### Request URL
http://*VNET_WEBAPI_HOST:PORT*/api/*VERSION*/mac_leases/*UUID*

### Method
PUT

### Request Parameters
+ *UUID*
  + *Required* **string** - The uuid of the mac_lease to update.
+ interface_uuid
  + *Optional* **string** - The uuid of interface 
+ mac_address
  + *OpRequired* **string** - The MAC address to lease.

### Example
    curl -s -X PUT \
    --data-urlencode interface_uuid=if-xy9tzrtv \
    --data-urlencode mac_address=08:00:27:10:03:01 \
    http://localhost:9090/api/1.0/mac_leases/ml-t0xjyews

### Response Elements
+ uuid
+ interface_id
+ ipv4_address
+ mac_address_id
+ created_at
+ updated_at
+ deleted_at
