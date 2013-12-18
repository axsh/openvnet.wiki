***

## Create
### Description
Create the new network_service.

### Request URL
http://*VNET_WEBAPI_HOST:PORT*/api/*VERSION*/network_services

### Method
POST

### Request Parameters
+ display_name
  + *Required* **string** - Human readable display name.
+ incoming_port
  + *Optional* **string** - The incoming port for this network service.
+ interface_uuid
  + *Optional* **string** - The interface uuid for this network service.
+ outgoing_port
  + *Optional* **string** - The outgoing port for this network service.
+ uuid
  + *Optional* **string** - If omitted, the systemdefault is used.

### Example
    curl -s -X POST \
    --data-urlencode uuid=ns-vnet1dhcp \
    --data-urlencode display_name=if-xy9tzrtv \
    --data-urlencode incoming_port=5 \
    --data-urlencode interface_uuid=if-xy9tzrtv \
    --data-urlencode outgoing_port=7 \
    http://localhost:9090/api/1.0/network_services

### Response Elements
+ uuid
+ display_name
+ incoming_port
+ interface uuid
+ outgoing_port
+ created_at - The created date of the network_service.
+ updated_at - The updated date of the network_service.



## List
### Description
Get list of network_service.

### Request URL
http://*VNET_WEBAPI_HOST:PORT*/api/*VERSION*/network_services

### Method
GET

### Request Parameters
None

### Example
    curl -s -X GET \
    http://localhost:9090/api/1.0/network_services

### Response Elements
List of the network_service, the element is the following.

+ uuid
+ display_name
+ incoming_port
+ interface uuid
+ outgoing_port
+ created_at
+ updated_at



## Show
### Description
Get specified network_service details.

### Request URL
http://*VNET_WEBAPI_HOST:PORT*/api/*VERSION*/network_services/*UUID*

### Method
GET

### Request Parameters
+ *UUID*
  + *Required* **string** - The uuid of the network_service.

### Example
    curl -s -X GET \
    http://localhost:9090/api/1.0/network_services/ns-vnet1dhcp

### Response Elements
+ uuid
+ display_name
+ incoming_port
+ interface uuid
+ outgoing_port
+ created_at
+ updated_at



## Delete
### Description
Delete specified network_service.

### Request URL
http://*VNET_WEBAPI_HOST:PORT*/api/*VERSION*/network_services/*UUID*

### Method
DELETE

### Request Parameters
+ *UUID*
  + *Required* **string** - The uuid of the network_service to delete.

### Example
    curl -s -X DELETE \
    http://localhost:9090/api/1.0/network_services/ns-vnet1dhcp

### Response Elements
+ uuid - The uuid of the deleted network_service.



## Update
### Description
Update specified network_service.

### Request URL
http://*VNET_WEBAPI_HOST:PORT*/api/*VERSION*/network_services/*UUID*

### Method
PUT

### Request Parameters
+ *UUID*
  + *Required* **string** - The uuid of the network_service to update.
+ display_name
  + *Optional* **string** - Human readable display name.
+ incoming_port
  + *Optional* **string** - The incoming port for this network service.
+ interface_uuid
  + *Optional* **string** - The interface uuid for this network service.
+ outgoing_port
  + *Optional* **string** - The outgoing port for this network service.

### Example
    curl -s -X PUT \
    --data-urlencode display_name=if-xy9tzrtv \
    --data-urlencode incoming_port=5 \
    --data-urlencode interface_uuid=if-xy9tzrtv \
    --data-urlencode outgoing_port=7 \
    http://localhost:9090/api/1.0/network_services/ns-vnet1dhcp

### Response Elements
+ uuid
+ display_name
+ incoming_port
+ interface uuid
+ outgoing_port
+ created_at
+ updated_at
