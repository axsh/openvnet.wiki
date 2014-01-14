# FLowTableの概要 #

## FlowTableによるルーティング

![RouterFlowTable](images/vnet_router_flowtable_img.gif)

## metadataの構造と使い方

metadataはOpenFlow1.1以上のバージョンでサポートされている、64bitのレジスタです。あるフローテーブルから別のフローテーブルへ情報を伝達するために使用されます。

OpenVNetで使われるmetadataは各ビット毎に役割が異なります。

- <64, 56]：metadata type field
- <56, 40]：metadata flag field
- <40, 32]：not in use
- <32,   0]：metadata value field

2013年12月24日現在、以下の値が定義されています。

### metadata type field

    METADATA_TYPE_SHIFT      = 56
    METADATA_TYPE_MASK       = (0xff << METADATA_TYPE_SHIFT)

    METADATA_TYPE_DATAPATH        = (0x1 << METADATA_TYPE_SHIFT)
    METADATA_TYPE_DP_ROUTE_LINK   = (0x2 << METADATA_TYPE_SHIFT)
    METADATA_TYPE_NETWORK         = (0x3 << METADATA_TYPE_SHIFT)
    METADATA_TYPE_PORT            = (0x4 << METADATA_TYPE_SHIFT)
    METADATA_TYPE_ROUTE           = (0x5 << METADATA_TYPE_SHIFT)
    METADATA_TYPE_ROUTE_LINK      = (0x6 << METADATA_TYPE_SHIFT)
    METADATA_TYPE_INTERFACE       = (0x7 << METADATA_TYPE_SHIFT)
    METADATA_TYPE_EDGE_TO_VIRTUAL = (0x8 << METADATA_TYPE_SHIFT)
    METADATA_TYPE_VIRTUAL_TO_EDGE = (0x9 << METADATA_TYPE_SHIFT)
    METADATA_TYPE_TUNNEL          = (0xa << METADATA_TYPE_SHIFT)
    METADATA_TYPE_DP_NETWORK      = (0xb << METADATA_TYPE_SHIFT)

### metadata flag field

    METADATA_FLAGS_SHIFT = 40
    METADATA_FLAGS_MASK = (0xffff << METADATA_FLAGS_SHIFT)

    METADATA_FLAG_VIRTUAL    = (0x001 << METADATA_FLAGS_SHIFT)
    METADATA_FLAG_PHYSICAL   = (0x002 << METADATA_FLAGS_SHIFT)
    METADATA_FLAG_LOCAL      = (0x004 << METADATA_FLAGS_SHIFT)
    METADATA_FLAG_REMOTE     = (0x008 << METADATA_FLAGS_SHIFT)
    METADATA_FLAG_FLOOD      = (0x010 << METADATA_FLAGS_SHIFT)     
    METADATA_FLAG_VIF        = (0x020 << METADATA_FLAGS_SHIFT)
    METADATA_FLAG_MAC2MAC    = (0x040 << METADATA_FLAGS_SHIFT)
    METADATA_FLAG_IGNORE_MAC2MAC = (0x100 << METADATA_FLAGS_SHIFT)

### metadataを用いたflowの例

    0-02       47       0 => in_port=2 actions=write_metadata:TYPE_INTERFACE|LOCAL(0x700040000000004/0xff000c00ffffffff),goto_table:TABLE_INTERFACE_EGRESS_CLASSIFIER(15)

あるdatapathの2番ポートがVMのNICと関連付けられていたとします。2番ポートに届いたパケットは上記flowの`actions=`以降に示されるアクションに従い処理されます。このflowで指定されているアクションは以下の2つです。

* write_metadata
 - metadata type field に `METADATA_TYPE_INTERFACE`
 - metadata flag field に `METADATA_FLAG_LOCAL`
 - metadata value field に 4

がそれぞれ指定されています。VMのNICから届いたパケットには`METADATA_TYPE_INTERFACE`を、パケット送信元とdatapathが同じ物理ホストに存在する場合は`METADATA_FLAG_LOCAL`を指定します。metadata value fieldにはOpenVNetのDBにあるInterfaceテーブルの各レコードのIDが指定されています。

* goto_table

指定したテーブルへ遷移します。ここでは15番テーブルが指定されています。


## cookieの構造と使い方

cookieは64ビットの値でflow毎に設定することができます。OpenVNetではflowを一意に探し出すIDとして使用しており、以下のようなビット構造を持っています。

- <64, 56]：cookie prefix field
- <56, 32]：cookie tag field
- <32,  0]：cookie ID

### cookie prefix field

    COOKIE_PREFIX_SHIFT = 56
    COOKIE_PREFIX_MASK = (0xff << COOKIE_PREFIX_SHIFT)

    COOKIE_PREFIX_DATAPATH       = 0x1
    COOKIE_PREFIX_DP_NETWORK     = 0x2
    COOKIE_PREFIX_DP_ROUTE_LINK  = 0x3
    COOKIE_PREFIX_NETWORK        = 0x4
    COOKIE_PREFIX_PORT           = 0x5
    COOKIE_PREFIX_ROUTE          = 0x6
    COOKIE_PREFIX_ROUTE_LINK     = 0x7
    COOKIE_PREFIX_SERVICE        = 0x8
    COOKIE_PREFIX_SWITCH         = 0x9
    COOKIE_PREFIX_TUNNEL         = 0xa
    COOKIE_PREFIX_VIF            = 0xb
    COOKIE_PREFIX_INTERFACE      = 0xc
    COOKIE_PREFIX_TRANSLATION    = 0xd
    COOKIE_PREFIX_FILTER         = 0xe
    COOKIE_PREFIX_CONNECTION     = 0xf

    COOKIE_TYPE_CONNECTION     = (COOKIE_PREFIX_CONNECTION << COOKIE_PREFIX_SHIFT)
    COOKIE_TYPE_DATAPATH       = (COOKIE_PREFIX_DATAPATH << COOKIE_PREFIX_SHIFT)
    COOKIE_TYPE_DP_NETWORK     = (COOKIE_PREFIX_DP_NETWORK << COOKIE_PREFIX_SHIFT)
    COOKIE_TYPE_DP_ROUTE_LINK  = (COOKIE_PREFIX_DP_ROUTE_LINK << COOKIE_PREFIX_SHIFT)
    COOKIE_TYPE_NETWORK        = (COOKIE_PREFIX_NETWORK << COOKIE_PREFIX_SHIFT)
    COOKIE_TYPE_PORT           = (COOKIE_PREFIX_PORT << COOKIE_PREFIX_SHIFT)
    COOKIE_TYPE_ROUTE          = (COOKIE_PREFIX_ROUTE << COOKIE_PREFIX_SHIFT)
    COOKIE_TYPE_ROUTE_LINK     = (COOKIE_PREFIX_ROUTE_LINK << COOKIE_PREFIX_SHIFT)
    COOKIE_TYPE_SERVICE        = (COOKIE_PREFIX_SERVICE << COOKIE_PREFIX_SHIFT)
    COOKIE_TYPE_SWITCH         = (COOKIE_PREFIX_SWITCH << COOKIE_PREFIX_SHIFT)
    COOKIE_TYPE_TUNNEL         = (COOKIE_PREFIX_TUNNEL << COOKIE_PREFIX_SHIFT)
    COOKIE_TYPE_VIF            = (COOKIE_PREFIX_VIF << COOKIE_PREFIX_SHIFT)
    COOKIE_TYPE_INTERFACE      = (COOKIE_PREFIX_INTERFACE << COOKIE_PREFIX_SHIFT)
    COOKIE_TYPE_TRANSLATION    = (COOKIE_PREFIX_TRANSLATION << COOKIE_PREFIX_SHIFT)
    COOKIE_TYPE_FILTER         = (COOKIE_PREFIX_FILTER << COOKIE_PREFIX_SHIFT)

### cookie tag field

    OPTIONAL_TYPE_MASK        = 0xf

    OPTIONAL_TYPE_TAG         = 0x1
    OPTIONAL_TYPE_IP_LEASE    = 0x2
    OPTIONAL_TYPE_MAC_LEASE   = 0x3
    OPTIONAL_TYPE_IP_RANGE    = 0x4

    OPTIONAL_VALUE_SHIFT      = 36
    OPTIONAL_VALUE_MASK       = 0xfffff

    TAG_ARP_REQUEST_INTERFACE = 0x1
    TAG_ARP_LOOKUP            = 0x4
    TAG_ARP_REPLY             = 0x5
    TAG_ICMP_REQUEST          = 0x6

### cookie ID

前述のmetadata value fieldと同様に、OpenVNetが使用するDBの各レコードのIDが指定されます。