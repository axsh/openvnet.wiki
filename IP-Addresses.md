
***

## Create
### Description
Create a new ip_address.

### Request URL
http://VNET_WEBAPI_HOST:PORT/api/ip_addresses

### Method
POST

### Request Parameters
<table>
<tr><th>parameter</th><th>type</th><th>required</th><th>description</th></tr>
<tr><td>ipv4_address</td><td>String</td><td>required</td><td>The ipv4 IP address to add.</td></tr>
</table>

### Response Elements
<table>
<tr><th>field</th><th>description</th></tr>
<tr><td>uuid</td><td>The uuid of the ip_address.</td></tr>
<tr><td>ipv4_address</td><td>The added ipv4 IP address.</td></tr>
<tr><td>created_at</td><td>The created date of the ip_address.</td></tr>
<tr><td>updated_at</td><td>The updated date of the ip_address.</td></tr>
</table>


## List
### Description
Get a list of ip_address.

### Request URL
http://VNET_WEBAPI_HOST:PORT/api/ip_addresses

### Method
GET

### Request Parameters
None

### Response Elements
List of the ip_address, the element is the following.
<table>
<tr><th>field</th><th>description</th></tr>
<tr><td>uuid</td><td>The uuid of the ip_address.</td></tr>
<tr><td>ipv4_address</td><td>The ipv4 IP address.</td></tr>
<tr><td>created_at</td><td>The created date of the ip_address.</td></tr>
<tr><td>updated_at</td><td>The updated date of the ip_address.</td></tr>
</table>


## Show
### Description
Get specified ip_address details.

### Request URL
http://VNET_WEBAPI_HOST:PORT/api/ip_addresses/UUID

### Method
GET

### Request Parameters
<table>
<tr><th>parameter</th><th>type</th><th>required</th><th>description</th></tr>
<tr><td>UUID</td><td>String</td><td>required</td><td>The uuid of the ip_address. It specifies by url-path of URL. See 'URL Request'.</td></tr>
</table>

### Response Elements
<table>
<tr><th>field</th><th>description</th></tr>
<tr><td>uuid</td><td>The uuid of the ip_address.</td></tr>
<tr><td>ipv4_address</td><td>The ipv4 IP address.</td></tr>
<tr><td>created_at</td><td>The created date of the ip_address.</td></tr>
<tr><td>updated_at</td><td>The updated date of the ip_address.</td></tr>
</table>

## Delete
### Description
Delete specified ip_address.

### Request URL
http://VNET_WEBAPI_HOST:PORT/api/ip_addresses/UUID

### Method
DELETE

### Request Parameters
<table>
<tr><th>parameter</th><th>type</th><th>required</th><th>description</th></tr>
<tr><td>UUID</td><td>String</td><td>required</td><td>The uuid of the ip_address to delete. It specifies by url-path of URL. See 'URL Request'.</td></tr>
</table>

### Response Elements
<table>
<tr><th>field</th><th>description</th></tr>
<tr><td>uuid</td><td>The uuid of the deleted ip_address.</td></tr>
</table>


## Update
### Description
Update specified ip_address.

### Request URL
http://VNET_WEBAPI_HOST:PORT/api/ip_addresses/UUID

### Method
PUT

### Request Parameters
<table>
<tr><th>parameter</th><th>type</th><th>required</th><th>description</th></tr>
<tr><td>UUID</td><td>String</td><td>required</td><td>The uuid of the ip_address to update. It specifies by url-path of URL. See 'URL Request'.</td></tr>
<tr><td>ipv4_address</td><td>String</td><td>optional</td><td>The ipv4 IP address to update.</td></tr>
</table>

### Response Elements
<table>
<tr><th>field</th><th>description</th></tr>
<tr><td>uuid</td><td>The uuid of the ip_address.</td></tr>
<tr><td>ipv4_address</td><td>The ipv4 IP address.</td></tr>
<tr><td>created_at</td><td>The created date of the ip_address.</td></tr>
<tr><td>updated_at</td><td>The updated date of the ip_address.</td></tr>
</table>
