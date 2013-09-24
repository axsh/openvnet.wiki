
***

## Create or Update
### Description
Create a new dhcp_rang or Update specified dhcp_rang.

### Request URL
http://VNET_WEBAPI_HOST:PORT/api/NETWORK_UUID/dhcp_ranges

### Method
POST

### Request Parameters
<table>
<tr><th>parameter</th><th>type</th><th>required</th><th>description</th></tr>
<tr><td>NETWORK_UUID</td><td>String</td><td>required</td><td>The uuid of the network to update the dhcp_range. It specifies by url-path of URL. See 'URL Request'.</td></tr>
<tr><td>uuid</td><td>String</td><td>optional</td><td>The uuid of the dhcp_range. In updating, it specifies.</td></tr>
<tr><td>range_begin</td><td>String</td><td>required</td><td>The start IP address of the dhcp range.</td></tr>
<tr><td>range_end</td><td>String</td><td>required</td><td>The end IP address of the dhcp range.</td></tr>
</table>

### Response Elements
<table>
<tr><th>field</th><th>description</th></tr>
<tr><td>uuid</td><td>The uuid of the network.</td></tr>
<tr><td>uuid</td><td>The list of the dhcp_range information. In this case, an element is one. See the table below for an element.</td></tr>
</table>

#### The dhcp_range information
<table>
<tr><th>field</th><th>description</th></tr>
<tr><td>uuid</td><td>The uuid of the dhcp_range.</td></tr>
<tr><td>network_id</td><td>The uuid of the network.</td></tr>
<tr><td>range_begin</td><td>The start IP address of the dhcp range.</td></tr>
<tr><td>range_end</td><td>The end IP address of the dhcp range.</td></tr>
<tr><td>created_at</td><td>The created date of the dhcp_range.</td></tr>
<tr><td>updated_at</td><td>The updated date of the dhcp_range.</td></tr>
</table>


## List
### Description
Get a list of dhcp_rang.

### Request URL
http://VNET_WEBAPI_HOST:PORT/api/UUID/dhcp_ranges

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
<tr><td>uuid</td><td>The list of the dhcp_range information. See the table below for an element.</td></tr>
</table>

#### The dhcp_range information
<table>
<tr><th>field</th><th>description</th></tr>
<tr><td>uuid</td><td>The uuid of the dhcp_range.</td></tr>
<tr><td>network_id</td><td>The uuid of the network.</td></tr>
<tr><td>range_begin</td><td>The start IP address of the dhcp range.</td></tr>
<tr><td>range_end</td><td>The end IP address of the dhcp range.</td></tr>
<tr><td>created_at</td><td>The created date of the dhcp_range.</td></tr>
<tr><td>updated_at</td><td>The updated date of the dhcp_range.</td></tr>
</table>


## Delete
### Description
Delete specified dhcp_rang.

### Request URL
http://VNET_WEBAPI_HOST:PORT/api/UUID/dhcp_ranges/DHCP_RANGE_UUID

### Method
DELETE

### Request Parameters
<table>
<tr><th>parameter</th><th>type</th><th>required</th><th>description</th></tr>
<tr><td>UUID</td><td>String</td><td>required</td><td>The uuid of the network. It specifies by url-path of URL. See 'URL Request'.</td></tr>
<tr><td>DHCP_RANGE_UUID</td><td>String</td><td>required</td><td>The uuid of the dhcp_range to delete. It specifies by url-path of URL. See 'URL Request'.</td></tr>
</table>

### Response Elements
<table>
<tr><th>field</th><th>description</th></tr>
<tr><td>uuid</td><td>The uuid of the network.</td></tr>
<tr><td>uuid</td><td>The list of the deleted dhcp_range information. In this case, an element is one. See the table below for an element.</td></tr>
</table>

#### The dhcp_range information
<table>
<tr><th>field</th><th>description</th></tr>
<tr><td>uuid</td><td>The uuid of the dhcp_range.</td></tr>
<tr><td>network_id</td><td>The uuid of the network.</td></tr>
<tr><td>range_begin</td><td>The start IP address of the dhcp range.</td></tr>
<tr><td>range_end</td><td>The end IP address of the dhcp range.</td></tr>
<tr><td>created_at</td><td>The created date of the dhcp_range.</td></tr>
<tr><td>updated_at</td><td>The updated date of the dhcp_range.</td></tr>
</table>