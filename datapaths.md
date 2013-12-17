***

## Create an datapath
### Description
Create the new datapath.

### Request URL
http://*VNET_WEBAPI_HOST:PORT*/api/*VERSION*/datapaths

### Method
POST

### Request Parameters
+ display_name
  + *Required* **string** - Human readable display name.
+ dpid
  + *Required* **string** - Hexadecimal id for the datapath.
+ node_id
  + *Required* **string** - The node id for the datapath.
+ dc_segment_uuid
  + *Optional* **string** - The datapath's dc segment uuid.
+ ipv4_address
  + *Optional* **string** - Ipv4 address for the datapath.
+ is_connected
  + *Optional* **fixnum** - Flag that detemines if the datapath is connected or not.
+ uuid
  + *Optional* **string** - If omitted, the systemdefault is used.


### Example
    curl -s -X POST \
    --data-urlencode uuid=dp-node1 \
    --data-urlencode display_name=node1 \
    --data-urlencode node_id=node1 \
    --data-urlencode dc_segment_uuid=ds-seg1 \
    --data-urlencode ipv4_address=172.16.20.10 \
    --data-urlencode dpid=0x00004e6d2b508f4c \
    http://localhost:9090/api/1.0/datapaths

### Response Elements
+ uuid
+ display_name
+ dc_segment_uuid
+ dpid
+ ipv4_address
+ is_connected
+ node_id
+ created_at - The created date of the datapath.
+ updated_at - The updated date of the datapath.



## List of datapath
### Description
Get list of datapaths.

### Request URL
http://*VNET_WEBAPI_HOST:PORT*/api/*VERSION*/datapaths

### Method
GET

### Request Parameters
None

### Example
    curl -s -X GET \
    http://localhost:9090/api/1.0/datapaths

### Response Elements
The list element is the following.

+ uuid
+ display_name
+ dc_segment_uuid
+ dpid
+ ipv4_address
+ is_connected
+ node_id
+ created_at
+ updated_at



## Show the datapath
### Description
Get the specified datapath details.

### Request URL
http://*VNET_WEBAPI_HOST:PORT*/api/*VERSION*/datapaths/*UUID*

### Method
GET

### Request Parameters
+ *UUID*
  + *Required* **string** -- The uuid of the datapath to refer to.

### Example
    curl -s -X GET \
    http://localhost:9090/api/1.0/datapaths/dp-node1

### Response Elements
+ uuid
+ display_name
+ dc_segment_uuid
+ dpid
+ ipv4_address
+ is_connected
+ node_id
+ created_at
+ updated_at



## Delete the datapath
### Description
Delete the specified datapath.

### Request URL
http://*VNET_WEBAPI_HOST:PORT*/api/*VERSION*/datapaths/*UUID*

### Method
DELETE

### Request Parameters
+ *UUID*
  + *Required* **string** - The uuid of the datapath to delete.

### Example
    curl -s -X DELETE \
    http://localhost:9090/api/1.0/datapaths/dp-node1

### Response Elements
+ uuid - The uuid of the deleted datapath.



## Update the datapath
### Description
Update the specified datapath.

### Request URL
http://*VNET_WEBAPI_HOST:PORT*/api/*VERSION*/datapaths/*UUID*

### Method
PUT

### Request Parameters
+ *UUID*
  + *Required* **string** - The UUID of the datapath to update.
+ dc_segment_uuid
  + *Optional* **string** - The datapath's dc segment uuid.
+ display_name
  + *Optional* **string** - Human readable display name.
+ dpid
  + *Optional* **string** - Hexadecimal id for the datapath.
+ ipv4_address
  + *Optional* **string** - Ipv4 address for the datapath.
+ is_connected
  + *Optional* **fixnum** - Flag that detemines if the datapath is connected or not.
+ node_id
  + *Optional* **string** - The node id for the datapath.

### Example
    curl -s -X PUT \
    --data-urlencode display_name=node11 \
    --data-urlencode node_id=node1 \
    --data-urlencode dc_segment_uuid=ds-seg1 \
    --data-urlencode ipv4_address=172.16.20.10 \
    --data-urlencode dpid=0x00004e6d2b508f4c \
    http://localhost:9090/api/1.0/datapaths/dp-node1

### Response Elements
+ uuid
+ display_name
+ dc_segment_uuid
+ dpid
+ ipv4_address
+ is_connected
+ node_id
+ created_at
+ updated_at



## Create the datapath_network 
### Description
Create the new datapath_network and associate datapath and network.

### Request URL
http://*VNET_WEBAPI_HOST:PORT*/api/*VERSION*/datapaths/*UUID*/networks/*NETWORK_UUID*

### Method
POST

### Request Parameters
+ *UUID*
  + *Required* **string** - The uuid of the datapath.
+ *NETWORK_UUID*
  + *Required* **string** - The uuid of the network to relate.
+ broadcast_mac_addr
  + *Required* **string** - The broadcast MAC address for mac2mac to use in this network.

### Example
    curl -s -X POST \
    --data-urlencode broadcast_mac_address=08:00:27:10:03:01 \
    http://localhost:9090/api/1.0/datapaths/dp-node1/networks/nw-public

### Response Elements
+ uuid - The uuid of datapath.
+ networks - The list of the network information.

#### The network information
+ network_uuid
+ broadcast_mac_address



## List of datapath_network 
### Description
Get list of datapath_networks relevant to the datapath.

### Request URL
http://*VNET_WEBAPI_HOST:PORT*/api/*VERSION*/datapaths/*UUID*/networks

### Method
GET

### Request Parameters
+ *UUID*
  + *Required* **string** - The uuid of the datapath.

### Example
    curl -s -X GET \
    http://localhost:9090/api/1.0/datapaths/dp-node1/networks

### Response Elements
+ uuid
+ networks - The list of the network information. See the table below for an element.

#### The network information
+ network_uuid
+ broadcast_mac_address



## Delete the datapath_network
### Description
Delete the datapath_network relevant to the specified datapath and network.

### Request URL
http://*VNET_WEBAPI_HOST:PORT*/api/*VERSION*/datapaths/*UUID*/networks/*NETWORK_UUID*

### Method
DELETE

### Request Parameters
+ *UUID*
  + *Required* **string** - The uuid of the datapath.
+ *NETWORK_UUID*
  + *Required* **string** - The uuid of the network.

### Example
    curl -s -X DELETE \
    http://localhost:9090/api/1.0/datapaths/dp-node1/networks/nw-public

### Response Elements
+ uuid - The uuid of the datapath.
+ networks - The list of the deleted datapath_network information. See the table below for an element.

#### The datapath_network information
+ network_uuid
+ broadcast_mac_address



## Create the datapath_route_link
### Description
Create the new datapath_route_link and associate datapath and route_link.

### Request URL
http://*VNET_WEBAPI_HOST:PORT*/api/*VERSION*/datapaths/*UUID*/route_links/*ROUTE_LINK_UUID*

### Method
POST

### Request Parameters
+ *UUID*
  + *Required* **string** - The uuid of the datapath.
+ *ROUTE_LINK_UUID*
  + *Required* **string** - The uuid of the route_link to relate.
+ interface_uuid
  + *Required* **string** - The uuid of interface.
+ mac_address
  + *Required* **string** - The mac address to use for this link.

### Example
    curl -s -X POST \
    http://localhost:9090/api/1.0/datapaths/dp-node1/route_links/rl-vnetlink1

### Response Elements
+ uuid - The uuid of the datapath.
+ route_links - The created datapath_route_link information. See the table below for an element.

#### The network information
+ route_link_uuid
+ mac_address
+ is_connected - Flag that detemines if the route_link is connected or not.



## List of datapath_route_link
### Description
Get list of datapath_route_links relevant to the datapath.

### Request URL
http://*VNET_WEBAPI_HOST:PORT*/api/*VERSION*/datapaths/*UUID*/route_links

### Method
GET

### Request Parameters
+ *UUID*
  + *Required* **string** - The uuid of the datapath.

### Example
    curl -s -X GET \
    http://localhost:9090/api/1.0/datapaths/*UUID*/route_links

### Response Elements
+ uuid - The uuid of the datapath.
+ route_links - The list of the datapath_route_link information. See the table below for an element.

#### The network information
+ route_link_uuid
+ mac_address
+ is_connected



## Delete the datapath_route_link
### Description
Delete the datapath_route_link relevant to the specified datapath and route_link.

### Request URL
http://*VNET_WEBAPI_HOST:PORT*/api/*VERSION*/datapaths/*UUID*/route_links/*ROUTE_LINK_UUID*

### Method
DELETE

### Request Parameters
+ *UUID*
  + *Required* **string** - The uuid of the datapath.
+ *ROUTE_LINK_UUID*
  + *Required* **string** - The uuid of the route_link to relate.

### Example
    curl -s -X DELETE \
    http://localhost:9090/api/1.0/datapaths/dp-node1/route_links/rl_vnetlink1

### Response Elements
+ uuid - The uuid of the datapath.
+ route_links - The deleted datapath_route_link information. See the table below for an element.
