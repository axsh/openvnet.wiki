
***

## Create
### Description
Create a new interfaces.

### Request URL
http://VNET_WEBAPI_HOST:PORT/api/interfaces

### Method
POST

### Request Parameters
<table>
<tr><th>parameter</th><th>type</th><th>required</th><th>description</th></tr>
<tr><td>display_name</td><td>String</td><td>optional</td><td>Human readable display name.</td></tr>
<tr><td>network_uuid</td><td>String</td><td>optional</td><td>The uuid of the network this interface is in.</td></tr>
<tr><td>ipvr_address</td><td>String</td><td>optional</td><td>The ipv4 address for this interface.</td></tr>
<tr><td>mac_address</td><td>String</td><td>required</td><td>The mac address for this interface.</td></tr>
<tr><td>owner_datapath_uuid</td><td>String</td><td>optional</td><td>The uuid of the datapath that owns this interface.</td></tr>
<tr><td>mode</td><td>String</td><td>optional</td><td>The network mode. Can be either 'vid' or 'simulated'.</td></tr>
</table>

### Response Elements
<table>
<tr><th>field</th><th>description</th></tr>
<tr><td>uuid</td><td>The uuid of the new interface.</td></tr>
<tr><td>display_name</td><td>Human readable display name.</td></tr>
<tr><td>network_uuid</td><td>The uuid of the network this interface is in.</td></tr>
<tr><td>ipvr_address</td><td>The ipv4 address for this interface.</td></tr>
<tr><td>mac_address</td><td>The mac address for this interface.</td></tr>
<tr><td>owner_datapath_uuid</td><td>The uuid of the datapath that owns this interface.</td></tr>
<tr><td>mode</td><td>The network mode. Can be either 'vid' or 'simulated'.</td></tr>
<tr><td>created_at</td><td>The created date of the interface.</td></tr>
<tr><td>updated_at</td><td>The updated date of the interface.</td></tr>
</table>


## List
### Description
Get a list of interfaces.

### Request URL
http://VNET_WEBAPI_HOST:PORT/api/interfaces

### Method
GET

### Request Parameters
None

### Response Elements
List of the interface, the element is the following.
<table>
<tr><th>field</th><th>description</th></tr>
<tr><td>uuid</td><td>The uuid of the interface.</td></tr>
<tr><td>display_name</td><td>Human readable display name.</td></tr>
<tr><td>network_uuid</td><td>The uuid of the network this interface is in.</td></tr>
<tr><td>ipvr_address</td><td>The ipv4 address for this interface.</td></tr>
<tr><td>mac_address</td><td>The mac address for this interface.</td></tr>
<tr><td>owner_datapath_uuid</td><td>The uuid of the datapath that owns this interface.</td></tr>
<tr><td>mode</td><td>The network mode. Can be either 'vid' or 'simulated'.</td></tr>
<tr><td>created_at</td><td>The created date of the interface.</td></tr>
<tr><td>updated_at</td><td>The updated date of the interface.</td></tr>
</table>


## Show
### Description
Get specified interfaces details.

### Request URL
http://VNET_WEBAPI_HOST:PORT/api/interfaces/UUID

### Method
GET

### Request Parameters
<table>
<tr><th>parameter</th><th>type</th><th>required</th><th>description</th></tr>
<tr><td>UUID</td><td>String</td><td>required</td><td>The uuid of the interface. It specifies by url-path of URL. See 'URL Request'.</td></tr>
</table>

### Response Elements
<table>
<tr><th>field</th><th>description</th></tr>
<tr><td>uuid</td><td>The uuid of the interface.</td></tr>
<tr><td>display_name</td><td>Human readable display name.</td></tr>
<tr><td>network_uuid</td><td>The uuid of the network this interface is in.</td></tr>
<tr><td>ipvr_address</td><td>The ipv4 address for this interface.</td></tr>
<tr><td>mac_address</td><td>The mac address for this interface.</td></tr>
<tr><td>owner_datapath_uuid</td><td>The uuid of the datapath that owns this interface.</td></tr>
<tr><td>mode</td><td>The network mode. Can be either 'vid' or 'simulated'.</td></tr>
<tr><td>created_at</td><td>The created date of the interface.</td></tr>
<tr><td>updated_at</td><td>The updated date of the interface.</td></tr>
</table>


## Delete
### Description
Delete specified interfaces.

### Request URL
http://VNET_WEBAPI_HOST:PORT/api/interfaces/UUID

### Method
DELETE

### Request Parameters
<table>
<tr><th>parameter</th><th>type</th><th>required</th><th>description</th></tr>
<tr><td>UUID</td><td>String</td><td>required</td><td>The uuid of the interface to delete. It specifies by url-path of URL. See 'URL Request'.</td></tr>
</table>

### Response Elements
<table>
<tr><th>field</th><th>description</th></tr>
<tr><td>uuid</td><td>The uuid of the deleted interface.</td></tr>
</table>


## Update
### Description
Update specified interfaces.

### Request URL
http://VNET_WEBAPI_HOST:PORT/api/interfaces/UUID

### Method
PUT

### Request Parameters
<table>
<tr><th>parameter</th><th>type</th><th>required</th><th>description</th></tr>
<tr><td>UUID</td><td>String</td><td>required</td><td>The uuid of the interface to update. It specifies by url-path of URL. See 'URL Request'.</td></tr>
<tr><td>display_name</td><td>String</td><td>optional</td><td>Human readable display name.</td></tr>
<tr><td>network_uuid</td><td>String</td><td>optional</td><td>The uuid of the network this interface is in.</td></tr>
<tr><td>ipvr_address</td><td>String</td><td>optional</td><td>The ipv4 address for this interface.</td></tr>
<tr><td>mac_address</td><td>String</td><td>required</td><td>The mac address for this interface.</td></tr>
<tr><td>owner_datapath_uuid</td><td>String</td><td>optional</td><td>The uuid of the datapath that owns this interface.</td></tr>
<tr><td>mode</td><td>String</td><td>optional</td><td>The network mode. Can be either 'vid' or 'simulated'.</td></tr>
</table>

### Response Elements
Interface information after updating.
<table>
<tr><th>field</th><th>description</th></tr>
<tr><td>uuid</td><td>The uuid of the interface.</td></tr>
<tr><td>display_name</td><td>Human readable display name.</td></tr>
<tr><td>network_uuid</td><td>The uuid of the network this interface is in.</td></tr>
<tr><td>ipvr_address</td><td>The ipv4 address for this interface.</td></tr>
<tr><td>mac_address</td><td>The mac address for this interface.</td></tr>
<tr><td>owner_datapath_uuid</td><td>The uuid of the datapath that owns this interface.</td></tr>
<tr><td>mode</td><td>The network mode. Can be either 'vid' or 'simulated'.</td></tr>
<tr><td>created_at</td><td>The created date of the interface.</td></tr>
<tr><td>updated_at</td><td>The updated date of the interface.</td></tr>
</table>