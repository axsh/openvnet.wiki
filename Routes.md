
***

## Create
### Description
Create a new route.

### Request URL
http://VNET_WEBAPI_HOST:PORT/api/routes

### Method
POST

### Request Parameters
<table>
<tr><th>parameter</th><th>type</th><th>required</th><th>description</th></tr>
<tr><td>interface_uuid</td><td>String</td><td>optional</td><td>The interface uuid for this route.</td></tr>
<tr><td>route_link_uuid</td><td>String</td><td>optional</td><td>The route link uuid for this route.</td></tr>
<tr><td>ipv4_network</td><td>String</td><td>required</td><td>The ipv4 address string for this route.</td></tr>
<tr><td>ipv4_prefix</td><td>String</td><td>optional</td><td>The ipv4 mask size (1 &lt;= prefix &lt;= 32).</td></tr>
<tr><td>ingress</td><td>String</td><td>optional</td><td>Flag to determine if this is an ingress route.</td></tr>
<tr><td>egress</td><td>String</td><td>optional</td><td>Flag to determine if this is an egress route.</td></tr>
</table>

### Response Elements
<table>
<tr><th>field</th><th>description</th></tr>
<tr><td>uuid</td><td>The uuid of the new route.</td></tr>
<tr><td>interface_uuid</td><td>The interface uuid for this route.</td></tr>
<tr><td>route_link_uuid</td><td>The route link uuid for this route.</td></tr>
<tr><td>ipv4_network</td><td>The ipv4 address string for this route.</td></tr>
<tr><td>ipv4_prefix</td><td>The ipv4 mask size (1 &lt;= prefix &lt;= 32).</td></tr>
<tr><td>ingress</td><td>Flag to determine if this is an ingress route.</td></tr>
<tr><td>egress</td><td>Flag to determine if this is an egress route.</td></tr>
<tr><td>created_at</td><td>The created date of the route.</td></tr>
<tr><td>updated_at</td><td>The updated date of the route.</td></tr>
</table>


## List
### Description
Get a list of route.

### Request URL
http://VNET_WEBAPI_HOST:PORT/api/routes

### Method
GET

### Request Parameters
None

### Response Elements
List of the route, the element is the following.
<table>
<tr><th>field</th><th>description</th></tr>
<tr><td>uuid</td><td>The uuid of the route.</td></tr>
<tr><td>interface_uuid</td><td>The interface uuid for this route.</td></tr>
<tr><td>route_link_uuid</td><td>The route link uuid for this route.</td></tr>
<tr><td>ipv4_network</td><td>The ipv4 address string for this route.</td></tr>
<tr><td>ipv4_prefix</td><td>The ipv4 mask size (1 &lt;= prefix &lt;= 32).</td></tr>
<tr><td>ingress</td><td>Flag to determine if this is an ingress route.</td></tr>
<tr><td>egress</td><td>Flag to determine if this is an egress route.</td></tr>
<tr><td>created_at</td><td>The created date of the route.</td></tr>
<tr><td>updated_at</td><td>The updated date of the route.</td></tr>
</table>


## Show
### Description
Get specified route details.

### Request URL
http://VNET_WEBAPI_HOST:PORT/api/routes/UUID

### Method
GET

### Request Parameters
<table>
<tr><th>parameter</th><th>type</th><th>required</th><th>description</th></tr>
<tr><td>UUID</td><td>String</td><td>required</td><td>The uuid of the route. It specifies by url-path of URL. See 'URL Request'.</td></tr>
</table>

### Response Elements
<table>
<tr><th>field</th><th>description</th></tr>
<tr><td>uuid</td><td>The uuid of the route.</td></tr>
<tr><td>interface_uuid</td><td>The interface uuid for this route.</td></tr>
<tr><td>route_link_uuid</td><td>The route link uuid for this route.</td></tr>
<tr><td>ipv4_network</td><td>The ipv4 address string for this route.</td></tr>
<tr><td>ipv4_prefix</td><td>The ipv4 mask size (1 &lt;= prefix &lt;= 32).</td></tr>
<tr><td>ingress</td><td>Flag to determine if this is an ingress route.</td></tr>
<tr><td>egress</td><td>Flag to determine if this is an egress route.</td></tr>
<tr><td>created_at</td><td>The created date of the route.</td></tr>
<tr><td>updated_at</td><td>The updated date of the route.</td></tr>
</table>


## Delete
### Description
Delete specified route.

### Request URL
http://VNET_WEBAPI_HOST:PORT/api/routes/UUID

### Method
DELETE

### Request Parameters
<table>
<tr><th>parameter</th><th>type</th><th>required</th><th>description</th></tr>
<tr><td>UUID</td><td>String</td><td>required</td><td>The uuid of the route to delete. It specifies by url-path of URL. See 'URL Request'.</td></tr>
</table>

### Response Elements
<table>
<tr><th>field</th><th>description</th></tr>
<tr><td>uuid</td><td>The uuid of the deleted route.</td></tr>
</table>


## Update
### Description
Update specified route.

### Request URL
http://VNET_WEBAPI_HOST:PORT/api/routes/UUID

### Method
PUT

### Request Parameters
<table>
<tr><th>parameter</th><th>type</th><th>required</th><th>description</th></tr>
<tr><td>UUID</td><td>String</td><td>required</td><td>The uuid of the route to update. It specifies by url-path of URL. See 'URL Request'.</td></tr>
<tr><td>interface_uuid</td><td>String</td><td>optional</td><td>The interface uuid for this route.</td></tr>
<tr><td>route_link_uuid</td><td>String</td><td>optional</td><td>The route link uuid for this route.</td></tr>
<tr><td>ipv4_network</td><td>String</td><td>optional</td><td>The ipv4 address string for this route.</td></tr>
<tr><td>ipv4_prefix</td><td>String</td><td>optional</td><td>The ipv4 mask size (1 &lt;= prefix &lt;= 32).</td></tr>
<tr><td>ingress</td><td>String</td><td>optional</td><td>Flag to determine if this is an ingress route.</td></tr>
<tr><td>egress</td><td>String</td><td>optional</td><td>Flag to determine if this is an egress route.</td></tr>
</table>

### Response Elements
Route information after updating.
<table>
<tr><th>field</th><th>description</th></tr>
<tr><td>uuid</td><td>The uuid of the route.</td></tr>
<tr><td>interface_uuid</td><td>The interface uuid for this route.</td></tr>
<tr><td>route_link_uuid</td><td>The route link uuid for this route.</td></tr>
<tr><td>ipv4_network</td><td>The ipv4 address string for this route.</td></tr>
<tr><td>ipv4_prefix</td><td>The ipv4 mask size (1 &lt;= prefix &lt;= 32).</td></tr>
<tr><td>ingress</td><td>Flag to determine if this is an ingress route.</td></tr>
<tr><td>egress</td><td>Flag to determine if this is an egress route.</td></tr>
<tr><td>created_at</td><td>The created date of the route.</td></tr>
<tr><td>updated_at</td><td>The updated date of the route.</td></tr>
</table>