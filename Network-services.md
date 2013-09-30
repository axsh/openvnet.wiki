
***

## Create
### Description
Create a new network_service.

### Request URL
http://VNET_WEBAPI_HOST:PORT/api/network_services

### Method
POST

### Request Parameters
<table>
<tr><th>parameter</th><th>type</th><th>required</th><th>description</th></tr>
<tr><td>display_name</td><td>String</td><td>required</td><td>Human readable display name.</td></tr>
<tr><td>interface_uuid</td><td>String</td><td>optional</td><td>The interface uuid for this network service.</td></tr>
<tr><td>incoming_port</td><td>String</td><td>optional</td><td>The incoming port for this network service.</td></tr>
<tr><td>outgoing_port</td><td>String</td><td>optional</td><td>The outgoing port for this network service.</td></tr>
</table>

### Response Elements
<table>
<tr><th>field</th><th>description</th></tr>
<tr><td>uuid</td><td>The uuid of the new network_service.</td></tr>
<tr><td>interface uuid</td><td>The interface uuid for this network service.</td></tr>
<tr><td>display_name</td><td>Human readable display name.</td></tr>
<tr><td>incoming_port</td><td>The incoming port for this network service.</td></tr>
<tr><td>outgoing_port</td><td>The outgoing port for this network service.</td></tr>
<tr><td>created_at</td><td>The created date of the network_service.</td></tr>
<tr><td>updated_at</td><td>The updated date of the network_service.</td></tr>
</table>


## List
### Description
Get a list of network_service.

### Request URL
http://VNET_WEBAPI_HOST:PORT/api/network_services

### Method
GET

### Request Parameters
None

### Response Elements
List of the network_service, the element is the following.
<table>
<tr><th>field</th><th>description</th></tr>
<tr><td>uuid</td><td>The uuid of the network_service.</td></tr>
<tr><td>interface uuid</td><td>The interface uuid for this network service.</td></tr>
<tr><td>display_name</td><td>Human readable display name.</td></tr>
<tr><td>incoming_port</td><td>The incoming port for this network service.</td></tr>
<tr><td>outgoing_port</td><td>The outgoing port for this network service.</td></tr>
<tr><td>created_at</td><td>The created date of the network_service.</td></tr>
<tr><td>updated_at</td><td>The updated date of the network_service.</td></tr>
</table>


## Show
### Description
Get specified network_service details.

### Request URL
http://VNET_WEBAPI_HOST:PORT/api/network_services/UUID

### Method
GET

### Request Parameters
<table>
<tr><th>parameter</th><th>type</th><th>required</th><th>description</th></tr>
<tr><td>UUID</td><td>String</td><td>required</td><td>The uuid of the network_service. It specifies by url-path of URL. See 'URL Request'.</td></tr>
</table>

### Response Elements
<table>
<tr><th>field</th><th>description</th></tr>
<tr><td>uuid</td><td>The uuid of the network_service.</td></tr>
<tr><td>interface uuid</td><td>The interface uuid for this network service.</td></tr>
<tr><td>display_name</td><td>Human readable display name.</td></tr>
<tr><td>incoming_port</td><td>The incoming port for this network service.</td></tr>
<tr><td>outgoing_port</td><td>The outgoing port for this network service.</td></tr>
<tr><td>created_at</td><td>The created date of the network_service.</td></tr>
<tr><td>updated_at</td><td>The updated date of the network_service.</td></tr>
</table>


## Delete
### Description
Delete specified network_service.

### Request URL
http://VNET_WEBAPI_HOST:PORT/api/network_services/UUID

### Method
DELETE

### Request Parameters
<table>
<tr><th>parameter</th><th>type</th><th>required</th><th>description</th></tr>
<tr><td>UUID</td><td>String</td><td>required</td><td>The uuid of the network_service to delete. It specifies by url-path of URL. See 'URL Request'.</td></tr>
</table>

### Response Elements
<table>
<tr><th>field</th><th>description</th></tr>
<tr><td>uuid</td><td>The uuid of the deleted network_service.</td></tr>
</table>

## Update
### Description
Update specified network_service.

### Request URL
http://VNET_WEBAPI_HOST:PORT/api/network_services/UUID

### Method
PUT

### Request Parameters
<table>
<tr><th>parameter</th><th>type</th><th>required</th><th>description</th></tr>
<tr><td>UUID</td><td>String</td><td>required</td><td>The uuid of the network_service to update. It specifies by url-path of URL. See 'URL Request'.</td></tr>
<tr><td>display_name</td><td>String</td><td>required</td><td>Human readable display name.</td></tr>
<tr><td>interface_uuid</td><td>String</td><td>optional</td><td>The interface uuid for this network service.</td></tr>
<tr><td>incoming_port</td><td>String</td><td>optional</td><td>The incoming port for this network service.</td></tr>
<tr><td>outgoing_port</td><td>String</td><td>optional</td><td>The outgoing port for this network service.</td></tr>
</table>

### Response Elements
Network Service information after updating.
<table>
<tr><th>field</th><th>description</th></tr>
<tr><td>uuid</td><td>The uuid of the updated network_service.</td></tr>
<tr><td>interface uuid</td><td>The interface uuid for this network service.</td></tr>
<tr><td>display_name</td><td>Human readable display name.</td></tr>
<tr><td>incoming_port</td><td>The incoming port for this network service.</td></tr>
<tr><td>outgoing_port</td><td>The outgoing port for this network service.</td></tr>
<tr><td>created_at</td><td>The created date of the network_service.</td></tr>
<tr><td>updated_at</td><td>The updated date of the network_service.</td></tr>
</table>