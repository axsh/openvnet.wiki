***

## Create
### Description
Create a new datapath.

### Request URL
http://VNET_WEBAPI_HOST:PORT/api/datapaths

### Method
POST

### Request Parameters
<table>
<tr><th>parameter</th><th>type</th><th>required</th><th>description</th></tr>
<tr><td>display_name</td><td>string</td><td>required</td><td>Human readable display name.</td></tr>
<tr><td>dpid</td><td>string</td><td>required</td><td>Hexadecimal id for the datapath.</td></tr>
<tr><td>node_id</td><td>string</td><td>required</td><td>The node id for the datapath.</td></tr>
<tr><td>uuid</td><td>string</td><td>optional</td><td>The uuid of the new datapath. A unique character string is specified within a datapaths table. </td></tr>
<tr><td>dc_segment_uuid</td><td>string</td><td>optional</td><td>The datapath's dc segment uuid.</td></tr>
<tr><td>ipv4_address</td><td>string</td><td>optional</td><td>Ipv4 address for the datapath.</td></tr>
<tr><td>is_connected</td><td>fixnum</td><td>optional</td><td>Flag that detemines if the datapath is connected or not.</td></tr>
</table>

### Response Elements
<table>
<tr><th>field</th><th>description</th></tr>
<tr><td>uuid</td><td>The uuid of the new datapath.</td></tr>
<tr><td>display_name</td><td>Human readable display name.</td></tr>
<tr><td>is_connected</td><td>Flag that detemines if the datapath is connected or not.</td></tr>
<tr><td>dpid</td><td>Hexadecimal id for the datapath.</td></tr>
<tr><td>dc_segment_uuid</td><td>The datapath's dc segment uuid.</td></tr>
<tr><td>ipv4_address</td><td>Ipv4 address for the datapath.</td></tr>
<tr><td>node_id</td><td>The node id for the datapath.</td></tr>
<tr><td>created_at</td><td>The created date of the datapath.</td></tr>
<tr><td>updated_at</td><td>The updated date of the datapath.</td></tr>
</table>


## List
### Description
Get a list of datapaths.

### Request URL
http://VNET_WEBAPI_HOST:PORT/api/datapaths

### Method
GET

### Request Parameters
None

### Response Elements
List of the datapath, the element is the following.
<table>
<tr><th>field</th><th>description</th></tr>
<tr><td>uuid</td><td>The uuid of the datapath.</td></tr>
<tr><td>display_name</td><td>Human readable display name.</td></tr>
<tr><td>is_connected</td><td>Flag that detemines if the datapath is connected or not.</td></tr>
<tr><td>dpid</td><td>Hexadecimal id for the datapath.</td></tr>
<tr><td>dc_segment_uuid</td><td>The datapath's dc segment uuid.</td></tr>
<tr><td>ipv4_address</td><td>Ipv4 address for the datapath.</td></tr>
<tr><td>node_id</td><td>The node id for the datapath</td></tr>
<tr><td>created_at</td><td>The created date of the datapath.</td></tr>
<tr><td>updated_at</td><td>The updated date of the datapath.</td></tr>
</table>


## Show
### Description
Get specified datapath details.

### Request URL
http://VNET_WEBAPI_HOST:PORT/api/datapaths/UUID

### Method
GET

### Request Parameters
<table>
<tr><th>parameter</th><th>type</th><th>required</th><th>description</th></tr>
<tr><td>UUID</td><td>string</td><td>required</td><td>The uuid of the datapath to refer to. It specifies by url-path of URL. See 'URL Request'.</td></tr>
</table>

### Response Elements
<table>
<tr><th>field</th><th>description</th></tr>
<tr><td>uuid</td><td>The uuid of the datapath.</td></tr>
<tr><td>display_name</td><td>Human readable display name.</td></tr>
<tr><td>is_connected</td><td>Flag that detemines if the datapath is connected or not.</td></tr>
<tr><td>dpid</td><td>Hexadecimal id for the datapath.</td></tr>
<tr><td>dc_segment_uuid</td><td>The datapath's dc segment uuid.</td></tr>
<tr><td>ipv4_address</td><td>Ipv4 address for the datapath.</td></tr>
<tr><td>node_id</td><td>The node id for the datapath</td></tr>
<tr><td>created_at</td><td>The created date of the datapath.</td></tr>
<tr><td>updated_at</td><td>The updated date of the datapath.</td></tr>
</table>


## Delete
### Description
Delete specified datapath.

### Request URL
http://VNET_WEBAPI_HOST:PORT/api/datapaths/UUID

### Method
DELETE

### Request Parameters
<table>
<tr><th>parameter</th><th>type</th><th>required</th><th>description</th></tr>
<tr><td>UUID</td><td>string</td><td>required</td><td>The uuid of the datapath to delete. It specifies by url-path of URL. See 'URL Request'.</td></tr>
</table>

### Response Elements
<table>
<tr><th>field</th><th>description</th></tr>
<tr><td>uuid</td><td>The uuid of the deleted datapath.</td></tr>
</table>


## Update
### Description
Update specified datapath.

### Request URL
http://VNET_WEBAPI_HOST:PORT/api/datapaths/UUID

### Method
PUT

### Request Parameters
<table>
<tr><th>parameter</th><th>type</th><th>required</th><th>description</th></tr>
<tr><td>UUID</td><td>string</td><td>required</td><td>The uuid of the datapath to update. It specifies by url-path of URL. See 'URL Request'.</td></tr>
<tr><td>display_name</td><td>string</td><td>optional</td><td>Human readable display name.</td></tr>
<tr><td>is_connected</td><td>fixnum</td><td>optional</td><td>Flag that detemines if the datapath is connected or not.</td></tr>
<tr><td>dpid</td><td>string</td><td>required</td><td>Hexadecimal id for the datapath.</td></tr>
<tr><td>dc_segment_uuid</td><td>string</td><td>optional</td><td>The datapath's dc segment uuid.</td></tr>
<tr><td>ipv4_address</td><td>string</td><td>optional</td><td>Ipv4 address for the datapath.</td></tr>
<tr><td>node_id</td><td>string</td><td>optional</td><td>The node id for the datapath.</td></tr>
</table>

### Response Elements
<table>
<tr><th>field</th><th>description</th></tr>
<tr><td>uuid</td><td>The uuid of the datapath.</td></tr>
<tr><td>display_name</td><td>Human readable display name.</td></tr>
<tr><td>is_connected</td><td>Flag that detemines if the datapath is connected or not.</td></tr>
<tr><td>dpid</td><td>Hexadecimal id for the datapath.</td></tr>
<tr><td>dc_segment_uuid</td><td>The datapath's dc segment uuid.</td></tr>
<tr><td>ipv4_address</td><td>Ipv4 address for the datapath.</td></tr>
<tr><td>node_id</td><td>The node id for the datapath</td></tr>
<tr><td>created_at</td><td>The created date of the datapath.</td></tr>
<tr><td>updated_at</td><td>The updated date of the datapath.</td></tr>
</table>


## Create datapath_network 
### Description
Create a new datapath_network to be related to datapath.

### Request URL
http://VNET_WEBAPI_HOST:PORT/api/datapaths/UUID/networks/NETWORK_UUID

### Method
POST

### Request Parameters
<table>
<tr><th>parameter</th><th>type</th><th>required</th><th>description</th></tr>
<tr><td>UUID</td><td>string</td><td>required</td><td>The uuid of the datapath. It specifies by url-path of URL. See 'URL Request'.</td></tr>
<tr><td>NETWORK_UUID</td><td>string</td><td>required</td><td>The uuid of the network to relate. It specifies by url-path of URL. See 'URL Request'.</td></tr>
<tr><td>broadcast_mac_addr</td><td>string</td><td>required</td><td>The broadcast MAC address for mac2mac to use in this network.</td></tr>
</table>

### Response Elements
<table>
<tr><th>field</th><th>description</th></tr>
<tr><td>uuid</td><td>The uuid of the datapath.</td></tr>
<tr><td>networks</td><td>The list of the network information. In this case, an element is one. See the table below for an element.</td></tr>
</table>

#### The network information
<table>
<tr><th>field</th><th>description</th></tr>
<tr><td>network_uuid</td><td>The uuid of the network.</td></tr>
<tr><td>broadcast_mac_address</td><td>The uuid of the datapath.</td></tr>
</table>


## List of datapath_network 
### Description
Get the list of datapath related datapath_network.

### Request URL
http://VNET_WEBAPI_HOST:PORT/api/datapaths/UUID/networks/

### Method
GET

### Request Parameters
<table>
<tr><th>parameter</th><th>type</th><th>required</th><th>description</th></tr>
<tr><td>UUID</td><td>string</td><td>required</td><td>The uuid of the datapath. It specifies by url-path of URL. See 'URL Request'.</td></tr>
</table>

### Response Elements
<table>
<tr><th>field</th><th>description</th></tr>
<tr><td>uuid</td><td>The uuid of the datapath.</td></tr>
<tr><td>networks</td><td>The list of the network information. See the table below for an element.</td></tr>
</table>

#### The network information
<table>
<tr><th>field</th><th>description</th></tr>
<tr><td>network_uuid</td><td>The uuid of the network.</td></tr>
<tr><td>broadcast_mac_address</td><td>The uuid of the datapath.</td></tr>
</table>


## Delete datapath_network
### Description
Delete datapath_network related datapath.

### Request URL
http://VNET_WEBAPI_HOST:PORT/api/datapaths/UUID/networks/NETWORK_UUID

### Method
DELETE

### Request Parameters
<table>
<tr><th>parameter</th><th>type</th><th>required</th><th>description</th></tr>
<tr><td>UUID</td><td>string</td><td>required</td><td>The uuid of the datapath. It specifies by url-path of URL. See 'URL Request'.</td></tr>
<tr><td>NETWORK_UUID</td><td>string</td><td>required</td><td>The uuid of the network. It specifies by url-path of URL. See 'URL Request'.</td></tr>
</table>

### Response Elements
<table>
<tr><th>field</th><th>description</th></tr>
<tr><td>uuid</td><td>The uuid of the datapath.</td></tr>
<tr><td>networks</td><td>The list of the deleted datapath_network information. See the table below for an element.</td></tr>
</table>

#### The datapath_network information
<table>
<tr><th>field</th><th>description</th></tr>
<tr><td>network_uuid</td><td>The uuid of the network.</td></tr>
<tr><td>broadcast_mac_address</td><td>The uuid of the datapath.</td></tr>
</table>


## Create route_link
### Description
Create a new route_link to be related to datapath.

### Request URL
http://VNET_WEBAPI_HOST:PORT/api/datapaths/UUID/route_links/ROUTE_LINK_UUID

### Method
POST

### Request Parameters
<table>
<tr><th>parameter</th><th>type</th><th>required</th><th>description</th></tr>
<tr><td>UUID</td><td>string</td><td>required</td><td>The uuid of the datapath. It specifies by url-path of URL. See 'URL Request'.</td></tr>
<tr><td>ROUTE_LINK_UUID</td><td>string</td><td>required</td><td>The uuid of the route_link to relate. It specifies by url-path of URL. See 'URL Request'.</td></tr>
<tr><td>link_mac_address</td><td>string</td><td>required</td><td>The mac address to use for this link.</td></tr>
</table>

### Response Elements
<table>
<tr><th>field</th><th>description</th></tr>
<tr><td>uuid</td><td>The uuid of the datapath.</td></tr>
<tr><td>route_links</td><td>The list of the route_link information. In this case, an element is one. See the table below for an element.</td></tr>
</table>

#### The route_link information
<table>
<tr><th>field</th><th>description</th></tr>
<tr><td>route_link_uuid</td><td>The uuid of the route_link.</td></tr>
<tr><td>mac_address</td><td>The mac_address for this link.</td></tr>
<tr><td>is_connected</td><td>Flag that detemines if the route_link is connected or not.</td></tr>
</table>


## List of route_link
### Description
Get the list of datapath related route_link.

### Request URL
http://VNET_WEBAPI_HOST:PORT/api/datapaths/UUID/route_links

### Method
GET

### Request Parameters
<table>
<tr><th>parameter</th><th>type</th><th>required</th><th>description</th></tr>
<tr><td>UUID</td><td>string</td><td>required</td><td>The uuid of the datapath. It specifies by url-path of URL. See 'URL Request'.</td></tr>
</table>

### Response Elements
<table>
<tr><th>field</th><th>description</th></tr>
<tr><td>uuid</td><td>The uuid of the datapath.</td></tr>
<tr><td>route_links</td><td>The list of the route_link information. See the table below for an element.</td></tr>
</table>

#### The route_link information
<table>
<tr><th>field</th><th>description</th></tr>
<tr><td>route_link_uuid</td><td>The uuid of the route_link.</td></tr>
<tr><td>mac_address</td><td>The mac_address for this link.</td></tr>
<tr><td>is_connected</td><td>Flag that detemines if the route_linkff is connected or not.</td></tr>
</table>


## Delete route_link
### Description
Delete the datapath related route_link.

### Request URL
http://VNET_WEBAPI_HOST:PORT/api/datapaths/UUID/route_links/ROUTE_LINK_UUID

### Method
DELETE

### Request Parameters
<table>
<tr><th>parameter</th><th>type</th><th>required</th><th>description</th></tr>
<tr><td>UUID</td><td>string</td><td>required</td><td>The uuid of the datapath. It specifies by url-path of URL. See 'URL Request'.</td></tr>
<tr><td>ROUTE_LINK_UUID</td><td>string</td><td>required</td><td>The uuid of the route_link to relate. It specifies by url-path of URL. See 'URL Request'.</td></tr>
</table>

### Response Elements
<table>
<tr><th>field</th><th>description</th></tr>
<tr><td>uuid</td><td>The uuid of the datapath.</td></tr>
<tr><td>route_links</td><td>The list of the deleted route_link information. See the table below for an element.</td></tr>
</table>

#### The route_link information
<table>
<tr><th>field</th><th>description</th></tr>
<tr><td>route_link_uuid</td><td>The uuid of the route_link.</td></tr>
<tr><td>mac_address</td><td>The mac_address for this link.</td></tr>
<tr><td>is_connected</td><td>Flag that detemines if the route_linkff is connected or not.</td></tr>
