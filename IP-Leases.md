***

## Create
### Description
Create the new ip_lease.

### Request URL
http://*VNET_WEBAPI_HOST:PORT*/api/*VERSION*/ip_leases

### Method
POST

### Request Parameters
+ ipv4_address
  + *Required* **string** - The uuid of the ip_address(v4) to lease.
+ mac_lease_uuid
  + *Required* **string** - The uuid of the mac_lease.
+ network_uuid
  + *Required* **string** - The uuid of the network to lease this ip in.
+ uuid
  + *Optional* **string** - If omitted, the systemdefault is used.

### Example
    curl -s -X POST \
    --data-urlencode uuid=il-uz18er3v \
    --data-urlencode ipv4_address=172.16.20.100 \
    --data-urlencode mac_lease_uuid=ml-t0xjyews \
    --data-urlencode network_uuid=nw-public \
    http://localhost:9090/api/1.0/ip_leases

### Response Elements
+ uuid
+ interface_id
+ ip_address_id
+ is_deleted
+ mac_lease_id
+ created_at - The created date of the ip_lease.
+ updated_at - The updated date of the ip_lease.
+ deleted_at - The deleted date of the ip_lease.



## List
### Description
Get list of ip_lease.

### Request URL
http://*VNET_WEBAPI_HOST:PORT*/api/*VERSION*/ip_leases

### Method
GET

### Request Parameters
None

### Example
    curl -s -X GET \
    http://localhost:9090/api/1.0/ip_leases

### Response Elements
List of the ip_lease, the element is the following.

+ uuid
+ interface_id
+ ip_address_id
+ is_deleted
+ mac_lease_id
+ created_at
+ updated_at
+ deleted_at



## Show
### Description
Get specified ip_lease details.

### Request URL
http://*VNET_WEBAPI_HOST:PORT*/api/*VERSION*/ip_leases/*UUID*

### Method
GET

### Request Parameters
+ *UUID*
  + *Required* **string** - The uuid of the ip_lease.

### Example
    curl -s -X GET \
    http://localhost:9090/api/1.0/ip_leases/il-uz18er3v

### Response Elements
+ uuid
+ interface_id
+ ip_address_id
+ is_deleted
+ mac_lease_id
+ created_at
+ updated_at
+ deleted_at



## Delete
### Description
Delete specified ip_lease.

### Request URL
http://*VNET_WEBAPI_HOST:PORT*/api/*VERSION*/ip_leases/*UUID*

### Method
DELETE

### Request Parameters
+ *UUID*
  + *Required* **string** - The uuid of the ip_lease to delete.

### Example
    curl -s -X DELETE \
    http://localhost:9090/api/1.0/ip_leases/il-uz18er3v

### Response Elements
+ uuid - The uuid of the deleted ip_lease.



## Update
### Description
Update specified ip_lease.

### Request URL
http://*VNET_WEBAPI_HOST:PORT*/api/*VERSION*/ip_leases/*UUID*

### Method
PUT

### Request Parameters
+ *UUID*
  + *Required* **string** - The uuid of the ip_lease to update.
+ ipv4_address
  + *Optional* **string** - The uuid of the ip_address(v4) to lease.
+ mac_lease_uuid
  + *Optional* **string** - The uuid of the mac_lease.
+ network_uuid
  + *Optional* **string** - The uuid of the network to lease this ip in.

### Example
    curl -s -X POST \
    --data-urlencode ipv4_address=172.16.20.100 \
    --data-urlencode mac_lease_uuid=ml-t0xjyews \
    --data-urlencode network_uuid=nw-public \
    http://localhost:9090/api/1.0/ip_leases/il-uz18er3v

### Response Elements
+ uuid
+ interface_id
+ ip_address_id
+ is_deleted
+ mac_lease_id
+ created_at
+ updated_at
+ deleted_at
