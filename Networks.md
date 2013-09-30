
***

## Create
### Description
Create a new network.

### Request URL
http://VNET_WEBAPI_HOST:PORT/api/networks

### Method
POST

### Request Parameters
<table>
<tr><th>parameter</th><th>type</th><th>required</th><th>description</th></tr>
<tr><td>display_name</td><td>String</td><td>required</td><td>Human readable display name.</td></tr>
<tr><td>ipv4_network</td><td>String</td><td>required</td><td>The ipv4 network address.</td></tr>
<tr><td>ipv4_prefix</td><td>String</td><td>optional</td><td>The ipv4 mask size (1 &lt;= prefix &lt;= 32).</td></tr>
<tr><td>domain_name</td><td>String</td><td>optional</td><td>The domain name.</td></tr>
<tr><td>network_mode</td><td>String</td><td>optional</td><td>The network mode. Can be either 'physical' or 'virtual'.</td></tr>
<tr><td>editable</td><td>String</td><td>optional</td><td>Flag that decides whether or not we can edit this network.</td></tr>
</table>

### Response Elements
<table>
<tr><th>field</th><th>description</th></tr>
<tr><td>uuid</td><td>The uuid of the new network.</td></tr>
<tr><td>display_name</td><td>Human readable display name.</td></tr>
<tr><td>ipv4_network</td><td>The ipv4 network address.</td></tr>
<tr><td>ipv4_prefix</td><td>The ipv4 mask size (1 &lt;= prefix &lt;= 32).</td></tr>
<tr><td>domain_name</td><td>The domain name.</td></tr>
<tr><td>network_mode</td><td>The network mode. Can be either 'physical' or 'virtual'.</td></tr>
<tr><td>editable</td><td>Flag that decides whether or not we can edit this network.</td></tr>
<tr><td>created_at</td><td>The created date of the network.</td></tr>
<tr><td>updated_at</td><td>The updated date of the network.</td></tr>
</table>


## List
### Description
Get a list of network.

### Request URL
http://VNET_WEBAPI_HOST:PORT/api/networks

### Method
GET

### Request Parameters
None

### Response Elements
List of the network, the element is the following.
<table>
<tr><th>field</th><th>description</th></tr>
<tr><td>uuid</td><td>The uuid of the network.</td></tr>
<tr><td>display_name</td><td>Human readable display name.</td></tr>
<tr><td>ipv4_network</td><td>The ipv4 network address.</td></tr>
<tr><td>ipv4_prefix</td><td>The ipv4 mask size (1 &lt;= prefix &lt;= 32).</td></tr>
<tr><td>domain_name</td><td>The domain name.</td></tr>
<tr><td>network_mode</td><td>The network mode. Can be either 'physical' or 'virtual'.</td></tr>
<tr><td>editable</td><td>Flag that decides whether or not we can edit this network.</td></tr>
<tr><td>created_at</td><td>The created date of the network.</td></tr>
<tr><td>updated_at</td><td>The updated date of the network.</td></tr>
</table>


## Show
### Description
Get specified network details.

### Request URL
http://VNET_WEBAPI_HOST:PORT/api/networks/UUID

### Method
GET

### Request Parameters
<table>
<tr><th>parameter</th><th>type</th><th>required</th><th>description</th></tr>
<tr><td>UUID</td><td>String</td><td>required</td><td>The uuid of the network. It specifies by url-path of URL. See 'URL Request'.</td></tr>
</table>

### Response Elements
<table>
<tr><th>field</th><th>description</th></tr>
<tr><td>uuid</td><td>The uuid of the network.</td></tr>
<tr><td>display_name</td><td>Human readable display name.</td></tr>
<tr><td>ipv4_network</td><td>The ipv4 network address.</td></tr>
<tr><td>ipv4_prefix</td><td>The ipv4 mask size (1 &lt;= prefix &lt;= 32).</td></tr>
<tr><td>domain_name</td><td>The domain name.</td></tr>
<tr><td>network_mode</td><td>The network mode. Can be either 'physical' or 'virtual'.</td></tr>
<tr><td>editable</td><td>Flag that decides whether or not we can edit this network.</td></tr>
<tr><td>created_at</td><td>The created date of the network.</td></tr>
<tr><td>updated_at</td><td>The updated date of the network.</td></tr>
</table>


## Delete
### Description
Delete specified network.

### Request URL
http://VNET_WEBAPI_HOST:PORT/api/networks/UUID

### Method
DELETE

### Request Parameters
<table>
<tr><th>parameter</th><th>type</th><th>required</th><th>description</th></tr>
<tr><td>UUID</td><td>String</td><td>required</td><td>The uuid of the network to delete. It specifies by url-path of URL. See 'URL Request'.</td></tr>
</table>

### Response Elements
<table>
<tr><th>field</th><th>description</th></tr>
<tr><td>uuid</td><td>The uuid of the deleted network.</td></tr>
</table>


## Update
### Description
Update specified network.

### Request URL
http://VNET_WEBAPI_HOST:PORT/api/networks/UUID

### Method
PUT

### Request Parameters
<table>
<tr><th>parameter</th><th>type</th><th>required</th><th>description</th></tr>
<tr><td>UUID</td><td>String</td><td>required</td><td>The uuid of the network to update. It specifies by url-path of URL. See 'URL Request'.</td></tr>
</table>

### Response Elements
Network information after updating.
<table>
<tr><th>field</th><th>description</th></tr>
<tr><td>uuid</td><td>The uuid of the updated network.</td></tr>
<tr><td>display_name</td><td>Human readable display name.</td></tr>
<tr><td>ipv4_network</td><td>The ipv4 network address.</td></tr>
<tr><td>ipv4_prefix</td><td>The ipv4 mask size (1 &lt;= prefix &lt;= 32).</td></tr>
<tr><td>domain_name</td><td>The domain name.</td></tr>
<tr><td>network_mode</td><td>The network mode. Can be either 'physical' or 'virtual'.</td></tr>
<tr><td>editable</td><td>Flag that decides whether or not we can edit this network.</td></tr>
<tr><td>created_at</td><td>The created date of the network.</td></tr>
<tr><td>updated_at</td><td>The updated date of the network.</td></tr>
</table>