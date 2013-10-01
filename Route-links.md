
***

## Create
### Description
Create a new route link.

### Request URL
http://VNET_WEBAPI_HOST:PORT/api/route_links

### Method
POST

### Request Parameters
<table>
<tr><th>parameter</th><th>type</th><th>required</th><th>description</th></tr>
<tr><td>mac_address</td><td>string</td><td>required</td><td>The mac address for this route link.</td></tr>
</table>

### Response Elements
<table>
<tr><th>field</th><th>description</th></tr>
<tr><td>uuid</td><td>The uuid of the new route link.</td></tr>
<tr><td>mac_address</td><td>The mac_address for this link.</td></tr>
<tr><td>created_at</td><td>The created date of the route link.</td></tr>
<tr><td>updated_at</td><td>The updated date of the route link.</td></tr>
</table>


## List
### Description
Get a list of route link.

### Request URL
http://VNET_WEBAPI_HOST:PORT/api/route_links

### Method
GET

### Request Parameters
None

### Response Elements
List of the route link, the element is the following.
<table>
<tr><th>field</th><th>description</th></tr>
<tr><td>uuid</td><td>The uuid of the route link.</td></tr>
<tr><td>mac_address</td><td>The mac_address for this route link.</td></tr>
<tr><td>created_at</td><td>The created date of the route link.</td></tr>
<tr><td>updated_at</td><td>The updated date of the route link.</td></tr>
</table>


## Show
### Description
Get specified route link details.

### Request URL
http://VNET_WEBAPI_HOST:PORT/api/route_links/UUID

### Method
GET

### Request Parameters
<table>
<tr><th>parameter</th><th>type</th><th>required</th><th>description</th></tr>
<tr><td>UUID</td><td>String</td><td>required</td><td>The uuid of the route link. It specifies by url-path of URL. See 'URL Request'.</td></tr>
</table>

### Response Elements
<table>
<tr><th>field</th><th>description</th></tr>
<tr><td>uuid</td><td>The uuid of the route link.</td></tr>
<tr><td>mac_address</td><td>The mac_address for this route link.</td></tr>
<tr><td>created_at</td><td>The created date of the route link.</td></tr>
<tr><td>updated_at</td><td>The updated date of the route link.</td></tr>
</table>


## Delete
### Description
Delete specified route link.

### Request URL
http://VNET_WEBAPI_HOST:PORT/api/route_links/UUID

### Method
DELETE

### Request Parameters
<table>
<tr><th>parameter</th><th>type</th><th>required</th><th>description</th></tr>
<tr><td>UUID</td><td>String</td><td>required</td><td>The uuid of the route link to delete. It specifies by url-path of URL. See 'URL Request'.</td></tr>
</table>

### Response Elements
<table>
<tr><th>field</th><th>description</th></tr>
<tr><td>uuid</td><td>The uuid of the deleted route link.</td></tr>
</table>


## Update
### Description
Update specified route link.

### Request URL
http://VNET_WEBAPI_HOST:PORT/api/route_links/UUID

### Method
PUT

### Request Parameters
<table>
<tr><th>parameter</th><th>type</th><th>required</th><th>description</th></tr>
<tr><td>UUID</td><td>String</td><td>optional</td><td>The uuid of the route link to update. It specifies by url-path of URL. See 'URL Request'.</td></tr>
<tr><td>mac_address</td><td>string</td><td>optional</td><td>The mac address for this route link.</td></tr>
</table>

### Response Elements
Route link information after updating.
<table>
<tr><th>field</th><th>description</th></tr>
<tr><td>uuid</td><td>The uuid of the route link.</td></tr>
<tr><td>mac_address</td><td>The mac_address for this route link.</td></tr>
<tr><td>created_at</td><td>The created date of the route link.</td></tr>
<tr><td>updated_at</td><td>The updated date of the route link.</td></tr>
</table>