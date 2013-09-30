
***

## Create
### Description
Create a new mac_address.

### Request URL
http://VNET_WEBAPI_HOST:PORT/api/mac_addresses

### Method
POST

### Request Parameters
<table>
<tr><th>parameter</th><th>type</th><th>required</th><th>description</th></tr>
<tr><td>mac_address</td><td>String</td><td>required</td><td>The mac address to add.</td></tr>
</table>

### Response Elements
<table>
<tr><th>field</th><th>description</th></tr>
<tr><td>uuid</td><td>The uuid of the added mac_address.</td></tr>
<tr><td>mac_address</td><td>The added MAC address.</td></tr>
<tr><td>created_at</td><td>The created date of the mac_address.</td></tr>
<tr><td>updated_at</td><td>The updated date of the mac_address.</td></tr>
</table>


## List
### Description
Get a list of mac_address.

### Request URL
http://VNET_WEBAPI_HOST:PORT/api/mac_addresses

### Method
GET

### Request Parameters
None

### Response Elements
List of the mac_address, the element is the following.
<table>
<tr><th>field</th><th>description</th></tr>
<tr><td>uuid</td><td>The uuid of the mac_address.</td></tr>
<tr><td>mac_address</td><td>The MAC address.</td></tr>
<tr><td>created_at</td><td>The created date of the mac_address.</td></tr>
<tr><td>updated_at</td><td>The updated date of the mac_address.</td></tr>
</table>


## Show
### Description
Get specified mac_address details.

### Request URL
http://VNET_WEBAPI_HOST:PORT/api/mac_addresses/UUID

### Method
GET

### Request Parameters
<table>
<tr><th>parameter</th><th>type</th><th>required</th><th>description</th></tr>
<tr><td>UUID</td><td>String</td><td>required</td><td>The uuid of the mac_address. It specifies by url-path of URL. See 'URL Request'.</td></tr>
</table>

### Response Elements
<table>
<tr><th>field</th><th>description</th></tr>
<tr><td>uuid</td><td>The uuid of the mac_address.</td></tr>
<tr><td>mac_address</td><td>The MAC address.</td></tr>
<tr><td>created_at</td><td>The created date of the mac_address.</td></tr>
<tr><td>updated_at</td><td>The updated date of the mac_address.</td></tr>
</table>


## Delete
### Description
Delete specified mac_address.

### Request URL
http://VNET_WEBAPI_HOST:PORT/api/mac_addresses/UUID

### Method
DELETE

### Request Parameters
<table>
<tr><th>parameter</th><th>type</th><th>required</th><th>description</th></tr>
<tr><td>UUID</td><td>String</td><td>required</td><td>The uuid of the mac_address to delete. It specifies by url-path of URL. See 'URL Request'.</td></tr>
</table>

### Response Elements
Deleted mac_address information.
<table>
<tr><th>field</th><th>description</th></tr>
<tr><td>uuid</td><td>The uuid of the mac_address.</td></tr>
<tr><td>mac_address</td><td>The MAC address.</td></tr>
<tr><td>created_at</td><td>The created date of the mac_address.</td></tr>
<tr><td>updated_at</td><td>The updated date of the mac_address.</td></tr>
</table>


## Update
### Description
Update specified mac_address.

### Request URL
http://VNET_WEBAPI_HOST:PORT/api/mac_addresses/UUID

### Method
PUT

### Request Parameters
<table>
<tr><th>parameter</th><th>type</th><th>required</th><th>description</th></tr>
<tr><td>UUID</td><td>String</td><td>required</td><td>The uuid of the mac_address to update. It specifies by url-path of URL. See 'URL Request'.</td></tr>
<tr><td>mac_address</td><td>String</td><td>optional</td><td>The MAC address.</td></tr>
</table>

### Response Elements
MAC Address information after updating.
<table>
<tr><th>field</th><th>description</th></tr>
<tr><td>uuid</td><td>The uuid of the mac_address.</td></tr>
<tr><td>mac_address</td><td>The MAC address.</td></tr>
<tr><td>created_at</td><td>The created date of the mac_address.</td></tr>
<tr><td>updated_at</td><td>The updated date of the mac_address.</td></tr>
</table>