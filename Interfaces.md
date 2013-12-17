***

## Create the interface
### Description
Create the new interface.

### Request URL
http://*VNET_WEBAPI_HOST:PORT*/*VERSION*/api/interfaces

### Method
POST

### Request Parameters
+ display_name
  + *Optional* **string** - Human readable display name.
+ ipv4_address
  + *Optional* **string** - The ipv4 address for this interface.
+ mac_address
  + *Optional* **string** - The mac address for this interface.
+ mode
  + *Optional* **string** - The network mode. `vif` `simulated` `edge`
+ network_uuid
  + *Optional* **string** - The uuid of the network this interface is in.
+ owner_datapath_uuid
  + *Optional* **string** - The uuid of the datapath that owns this interface.
+ port_name
  + *Optional* **string** - The name of port.
+ uuid
  + *Optional* **string** - If omitted, the systemdefault is used.

### Example
    curl -s -X POST \
    --data-urlencode display_name=if-xy9tzrtv \
    --data-urlencode ipv4_address=172.16.20.203 \
    --data-urlencode mac_address=52:54:00:3a:66:43 \
    --data-urlencode mode=external \
    --data-urlencode network_uuid=nw-public \
    --data-urlencode owner_datapath_uuid=dp-node1 \
    --data-urlencode uuid=if-xy9tzrtv \
    http://localhost:9090/api/1.0/interfaces

### Response Elements
+ uuid
+ active_datapath_id
+ display_name
+ ipv4_address
+ mac_address
+ mode
+ network_uuid
+ owner_datapath_id
+ port_name
+ created_at - The created date of the interface.
+ updated_at - The updated date of the interface.



## List of intafaces
### Description
Get list of interfaces.

### Request URL
http://*VNET_WEBAPI_HOST:PORT*/api/*VERSION*/interfaces

### Method
GET

### Request Parameters
None

### Example
    curl -s -X GET \
    http://localhost:9090/api/1.0/interfaces

### Response Elements
List of the interface, the element is the following.

+ uuid
+ active_datapath_id
+ display_name
+ ipv4_address
+ mac_address
+ mode
+ owner_datapath_id
+ port_name
+ created_at - The created date of the interface.
+ updated_at - The updated date of the interface.



## Show the interface
### Description
Get the specified interface details.

### Request URL
http://*VNET_WEBAPI_HOST:PORT*/api/*VERSION*/interfaces/*UUID*

### Method
GET

### Request Parameters
+ *UUID*
  + *Required* **string** -- The uuid of the interface.

### Example
    curl -s -X GET \
    http://localhost:9090/api/1.0/interfaces/if-xy9tzrtv


### Response Elements
+ uuid
+ active_datapath_id
+ display_name
+ ipv4_address
+ mac_address
+ mode
+ owner_datapath_id
+ port_name
+ created_at - The created date of the interface.
+ updated_at - The updated date of the interface.



## Delete the interface
### Description
Delete the specified interface.

### Request URL
http://*VNET_WEBAPI_HOST:PORT*/api/*VERSION*/interfaces/*UUID*

### Method
DELETE

### Request Parameters
+ *UUID*
  + *Required* **string** - The uuid of the interface to delete.
</table>

### Example
    curl -s -X DELETE \
    http://localhost:9090/api/1.0/interfaces/if-xy9tzrtv

### Response Elements
+ uuid - The uuid of the deleted interface.



## Update the interface
### Description
Update the specified interface.

### Request URL
http://*VNET_WEBAPI_HOST:PORT*/api/*VERSION*/interfaces/*UUID*

### Method
PUT

### Request Parameters
+ *UUID*
  + *Required* **string** - The uuid of interface to update.
+ display_name
  + *Optional* **string** - Human readable display name.
+ ipv4_address
  + *Optional* **string** - The ipv4 address for this interface.
+ mac_address
  + *Optional* **string** - The mac address for this interface.
+ mode
  + *Optional* **string** - The network mode. `vif` `simulated` `edge`
+ network_uuid
  + *Optional* **string** - The uuid of the network this interface is in.
+ owner_datapath_uuid
  + *Optional* **string** - The uuid of the datapath that owns this interface.
+ port_name
  + *Optional* **string** - The name of port.

### Example
    curl -s -X PUT \
    --data-urlencode display_name=if-xy9tzrtv \
    --data-urlencode ipv4_address=172.16.20.203 \
    --data-urlencode mac_address=52:54:00:3a:66:43 \
    --data-urlencode mode=external \
    --data-urlencode network_uuid=nw-public \
    --data-urlencode owner_datapath_uuid=dp-node1 \
    http://localhost:9090/api/1.0/interfaces/if-xy9tzrtv

### Response Elements
+ uuid
+ active_datapath_id
+ display_name
+ ipv4_address
+ mac_address
+ mode
+ owner_datapath_id
+ port_name
+ created_at - The created date of the interface.
+ updated_at - The updated date of the interface.



## Set the security_group
### Description
Set the specified security_group to the interface.

### Request URL
http://*VNET_WEBAPI_HOST:PORT*/api/*VERSION*/interfaces/*UUID*/security_groups/*SECURITY_GROUP_UUID*

### Method
POST

### Request Parameters
+ *UUID*
  + *Required* **string** - The uuid of interface.
+ *SECURITY_GROUP_UUID*
  + *Required* **string** - The uuid of security_group.

### Example
    curl -s -X POST \
    http://localhost:9090/api/1.0/interfaces/if-xy9tzrtv/security_groups/sg-l0kk3aje

### Response Elements
+ uuid - The uuid of interface.
+ security_groups - The list of the security_group information.

#### The security_group information
+ uuid
+ display_name
+ rules
+ description



## List of security_groups
### Description
Get list of security_groups relevant to the interface.

### Request URL
http://*VNET_WEBAPI_HOST:PORT*/api/*VERSION*/interfaces/*UUID*/security_groups

### Method
GET

### Request Parameters
+ *UUID*
  + *Required* **string** - The uuid of interface.

### Example
    curl -s -X GET \
    http://localhost:9090/api/1.0/interfaces/if-xy9tzrtv/security_groups

### Response Elements
+ uuid - The uuid of interface.
+ security_groups - The list of the security_group information.

#### The security_group information
+ uuid
+ display_name
+ rules
+ description



## Release the security_group
### Description
Get list of security_groups relevant to the interface.

### Request URL
http://*VNET_WEBAPI_HOST:PORT*/api/*VERSION*/interfaces/*UUID*/security_groups/*SECURITY_GROUP_UUID*

### Method
DELETE

### Request Parameters
+ *UUID*
  + *Required* **string** - The uuid of interface.
+ *SECURITY_GROUP_UUID*
  + *Required* **string** - The uuid of security_group to release.

### Example
    curl -s -X DELETE \
    http://localhost:9090/api/1.0/interfaces/if-xy9tzrtv/security_groups/sg-l0kk3aje

### Response Elements
### Response Elements
+ uuid - The uuid of interface.
+ security_groups - The list of the released security_group information.

#### The security_group information
+ uuid
+ display_name
+ rules
+ description
