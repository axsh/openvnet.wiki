
***

## Create
### Description
Create a new ip_lease.

### Request URL
http://VNET_WEBAPI_HOST:PORT/api/ip_leases

### Method
POST

### Request Parameters
<table>
<tr><th>parameter</th><th>type</th><th>required</th><th>description</th></tr>
<tr><td>network_uuid</td><td>String</td><td>required</td><td>The uuid of the network to lease this ip in.</td></tr>
<tr><td>vif_uuid</td><td>String</td><td>required</td><td>The uuid of the vif to lease this ip to.</td></tr>
<tr><td>ip_address_uuid</td><td>String</td><td>required</td><td>The uuid of the ip_address to lease.</td></tr>
<tr><td>alloc_type</td><td>String</td><td>optional</td><td>The allocate type for this ip address.</td></tr>
</table>

### Response Elements
<table>
<tr><th>field</th><th>description</th></tr>
<tr><td>uuid</td><td>The uuid of the ip_lease.</td></tr>
<tr><td>network_uuid</td><td>The uuid of the network which leased the IP address.</td></tr>
<tr><td>vif_uuid</td><td>The uuid of the vif which was leased the IP address.</td></tr>
<tr><td>ip_address_uuid</td><td>The uuid of the ip_address.</td></tr>
<tr><td>alloc_type</td><td>The allocate type for this ip address.</td></tr>
<tr><td>created_at</td><td>The created date of the ip_lease.</td></tr>
<tr><td>updated_at</td><td>The updated date of the ip_lease.</td></tr>
<tr><td>deleted_at</td><td>The deleted date of the ip_lease.</td></tr>
<tr><td>is_deleted</td><td>Flag that determines if ip_lease is deleted or not.</td></tr>
</table>


## List
### Description
Get a list of ip_lease.

### Request URL
http://VNET_WEBAPI_HOST:PORT/api/ip_leases

### Method
GET

### Request Parameters
None

### Response Elements
List of the ip_lease, the element is the following.
<table>
<tr><th>field</th><th>description</th></tr>
<tr><td>uuid</td><td>The uuid of the ip_lease.</td></tr>
<tr><td>network_uuid</td><td>The uuid of the network which leased the IP address.</td></tr>
<tr><td>vif_uuid</td><td>The uuid of the vif which was leased the IP address.</td></tr>
<tr><td>ip_address_uuid</td><td>The uuid of the ip_address.</td></tr>
<tr><td>alloc_type</td><td>The allocate type for this ip address.</td></tr>
<tr><td>created_at</td><td>The created date of the ip_lease.</td></tr>
<tr><td>updated_at</td><td>The updated date of the ip_lease.</td></tr>
<tr><td>deleted_at</td><td>The deleted date of the ip_lease.</td></tr>
<tr><td>is_deleted</td><td>Flag that determines if ip_lease is deleted or not.</td></tr>
</table>


## Show
### Description
Get specified ip_lease details.

### Request URL
http://VNET_WEBAPI_HOST:PORT/api/ip_leases/UUID

### Method
GET

### Request Parameters
<table>
<tr><th>parameter</th><th>type</th><th>required</th><th>description</th></tr>
<tr><td>UUID</td><td>String</td><td>required</td><td>The uuid of the ip_lease. It specifies by url-path of URL. See 'URL Request'.</td></tr>
</table>

### Response Elements
<table>
<tr><th>field</th><th>description</th></tr>
<tr><td>uuid</td><td>The uuid of the ip_lease.</td></tr>
<tr><td>network_uuid</td><td>The uuid of the network which leased the IP address.</td></tr>
<tr><td>vif_uuid</td><td>The uuid of the vif which was leased the IP address.</td></tr>
<tr><td>ip_address_uuid</td><td>The uuid of the ip_address.</td></tr>
<tr><td>alloc_type</td><td>The allocate type for this ip address.</td></tr>
<tr><td>created_at</td><td>The created date of the ip_lease.</td></tr>
<tr><td>updated_at</td><td>The updated date of the ip_lease.</td></tr>
<tr><td>deleted_at</td><td>The deleted date of the ip_lease.</td></tr>
<tr><td>is_deleted</td><td>Flag that determines if ip_lease is deleted or not.</td></tr>
</table>


## Delete
### Description
Delete specified ip_lease.

### Request URL
http://VNET_WEBAPI_HOST:PORT/api/ip_leases/UUID

### Method
DELETE

### Request Parameters
<table>
<tr><th>parameter</th><th>type</th><th>required</th><th>description</th></tr>
<tr><td>UUID</td><td>String</td><td>required</td><td>The uuid of the ip_lease to delete. It specifies by url-path of URL. See 'URL Request'.</td></tr>
</table>

### Response Elements
<table>
<tr><th>field</th><th>description</th></tr>
<tr><td>uuid</td><td>The uuid of the deleted ip_lease.</td></tr>
</table>


## Update
### Description
Update specified ip_lease.

### Request URL
http://VNET_WEBAPI_HOST:PORT/api/ip_leases/UUID

### Method
PUT

### Request Parameters
<table>
<tr><th>parameter</th><th>type</th><th>required</th><th>description</th></tr>
<tr><td>UUID</td><td>String</td><td>required</td><td>The uuid of the ip_lease to update. It specifies by url-path of URL. See 'URL Request'.</td></tr>
<tr><td>network_uuid</td><td>String</td><td>optional</td><td>The uuid of the network to lease this ip in.</td></tr>
<tr><td>vif_uuid</td><td>String</td><td>optional</td><td>The uuid of the vif to lease this ip to.</td></tr>
<tr><td>ip_address_uuid</td><td>String</td><td>optional</td><td>The uuid of the ip_address to lease.</td></tr>
<tr><td>alloc_type</td><td>String</td><td>optional</td><td>The allocate type for this ip address.</td></tr>
</table>

### Response Elements
<table>
<tr><th>field</th><th>description</th></tr>
<tr><td>uuid</td><td>The uuid of the ip_lease.</td></tr>
<tr><td>network_uuid</td><td>The uuid of the network which leased the IP address.</td></tr>
<tr><td>vif_uuid</td><td>The uuid of the vif which was leased the IP address.</td></tr>
<tr><td>ip_address_uuid</td><td>The uuid of the ip_address.</td></tr>
<tr><td>alloc_type</td><td>The allocate type for this ip address.</td></tr>
<tr><td>created_at</td><td>The created date of the ip_lease.</td></tr>
<tr><td>updated_at</td><td>The updated date of the ip_lease.</td></tr>
<tr><td>deleted_at</td><td>The deleted date of the ip_lease.</td></tr>
<tr><td>is_deleted</td><td>Flag that determines if ip_lease is deleted or not.</td></tr>
</table>