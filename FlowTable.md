# FlowTableの概要 #

## FlowTableによるルーティング

![RouterFlowTable](images/vnet_router_flowtable_img.gif)


# Flows

- [[host1|flow_vna1.txt]]
- [[host2|flow_vna2.txt]]
- [[host3|flow_vna3.txt]]

## metadataの構造と使い方

metadataはOpenFlow1.1以上のバージョンでサポートされている、64bitのレジスタです。あるフローテーブルから別のフローテーブルへ情報を伝達するために使用されます。

OpenVNetで使われるmetadataは各ビット毎に役割が異なります。

- <64, 56]：metadata type field
- <56, 40]：metadata flag field
- <40, 32]：not in use
- <32,   0]：metadata value field

2013年12月26日現在以下の値が定義されています。
（commit ID: 8702bb70c67b026f98bea1ce5e464d13785cb09f　のコミットを基に検証しました）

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

# シナリオに基づくflowの読み方

## MAC2MAC

下記のようなシナリオを想定します

![MAC2MAC](images/scenario.jpg)

シナリオではhost1にあるVM1とhost3にあるVM5が通信するものとし、構成に必要なDBは全て設定済みとします。VM1からVM5へARP REQUESTを送信する場合どのようにflowが選択されるのかについて見ていきます。


    0-02      221       0 => in_port=2 actions=write_metadata:TYPE_INTERFACE|LOCAL(0x700040000000004/0xff000c00ffffffff),goto_table:TABLE_INTERFACE_EGRESS_CLASSIFIER(15)


VM1が2番ポートと関連付けられているため、2番ポートに届いたパケットは上記flowの`actions=`以降に示されるアクションに従い処理されます。このflowで指定されているアクションは以下の2つです。

* write_metadata
 - metadata type field に `METADATA_TYPE_INTERFACE`
 - metadata flag field に `METADATA_FLAG_LOCAL`
 - metadata value field に 4

がそれぞれ指定されています。VMのNICから届いたパケットには`METADATA_TYPE_INTERFACE`を、パケット送信元とdatapathが同じ物理ホストに存在する場合は`METADATA_FLAG_LOCAL`を指定します。metadata value fieldにはOpenVNetのDBにあるInterfaceテーブルの各レコードのIDが指定されています。

* goto_table

指定したテーブルへ遷移します。ここでは15番テーブルが指定されています。


    15-40        5       0 => arp,metadata=TYPE_INTERFACE(0x700000000000004/0xff000000ffffffff),dl_src=02:00:00:00:00:01,arp_spa=10.101.0.10,arp_sha=02:00:00:00:00:01 actions=write_metadata:TYPE_NETWORK(0x300000000000002/0xff000000ffffffff),goto_table:TABLE_INTERFACE_EGRESS_FILTER(18)


15番テーブルでは上のflowが選択されます。0番テーブルのflowで書き込んだmetadataを用いてマッチさせ、パケット送信元のMACアドレス、IPアドレスを調べています。
送信元は仮想ネットワーク2番に所属しているので、metadata type fieldに`METADATA_TYPE_NETWORK`とmetadata value fieldに仮想ネットワークIDとして2を書き込んでmetadataとします。


    18-00      612       0 =>  actions=goto_table:TABLE_NETWORK_SRC_CLASSIFIER(20)

15番テーブルから18番テーブルへ遷移します。18番テーブルに設定されてるflowに従い20番テーブルへ遷移します。

    20-40      369       0 => metadata=TYPE_NETWORK(0x300000000000002/0xff000000ffffffff) actions=goto_table:TABLE_VIRTUAL_SRC(21)

20番テーブルではmetadataに設定されてる仮想ネットワークIDを基にどのテーブルに遷移するか決めています。ここでは21番テーブルへ遷移します。

    21-90      432       0 => metadata=LOCAL(0x40000000000/0xc0000000000) actions=goto_table:TABLE_ROUTE_INGRESS_INTERFACE(30)

21番テーブルではパケットをどこへルーティングさせるか決定するための前処理を行っています。metadataに`METADATA_FLAG_LOCAL`が設定されているため30番へ遷移します。

    30-00      844       0 =>  actions=goto_table:TABLE_NETWORK_DST_CLASSIFIER(40)
    40-40      307       0 => metadata=TYPE_NETWORK(0x300000000000002/0xff000000ffffffff) actions=goto_table:TABLE_VIRTUAL_DST(41)
    41-30       12       0 => dl_dst=ff:ff:ff:ff:ff:ff actions=goto_table:TABLE_FLOOD_SIMULATED(50)

30番、40番、41番と遷移し、41番テーブルで送信先アドレスを確認します。BROADCASTパケットを送るため50番テーブル以降でパケットをfloodingします。


    50-00        9       0 =>  actions=goto_table:TABLE_FLOOD_LOCAL(51)
    51-01        3       0 => metadata=TYPE_NETWORK(0x300000000000002/0xff000000ffffffff) actions=output:2,goto_table:TABLE_FLOOD_SEGMENT(52)

`output:2`で2番ポートにパケットを送信しますが、`in_port`が2番なためこのアクションは無視されます。

    52-01        2       0 => metadata=TYPE_NETWORK(0x300000000000002/0xff000000ffffffff) actions=set_field:02:00:00:bb:00:01->eth_dst,output:1,set_field:ff:ff:ff:ff:ff:ff->eth_dst,goto_table:TABLE_FLOOD_TUNNELS(53)

52番テーブルでは宛先MACアドレスを変更して1番ポートに送信しています。1番ポートはeth0と関連付けられているため、物理ネットワークへとパケットが流れます。
変更したMACアドレスはOpenVNet内で使われるMACアドレスで、仮想ネットワーク2番に対するブロードキャストパケットであることを識別するために使われます。

    53-01        2       0 => metadata=TYPE_NETWORK(0x300000000000002/0xff000000ffffffff) actions=set_field:0x80000002->tun_id,output:19


物理L3ネットワークをまたいでパケットを送信する場合はGREトンネルが用いられます。Tunnel IDに仮想ネットワークIDを指定しGREトンネルのポートへ送信します。宛先MACアドレスはff:ff:ff:ff:ff:ffを指定します。


ここまでで、host1からhost3へとパケットが送信されました。以降はhost3内でどのようにflowが選択されるかについて見ていきます。

    0-00      345       0 =>  actions=write_metadata:REMOTE(0x80000000000/0xc0000000000),goto_table:TABLE_TUNNEL_PORTS(3)
    0-01        2       0 => tun_id=0 actions=drop

host3に到着したパケットにもしTunnel IDが付加されていなかった場合は（tun_id=0）パケットが破棄されます。もしTunnel IDが付加されている場合はmetadataに`METADATA_FLAG_REMOTE`を書き込んで3番テーブルへ遷移します。

    3-30      175       0 => in_port=38 actions=goto_table:TABLE_TUNNEL_NETWORK_IDS(4)


`in_port=36`はGREトンネルのポートであるため、4番テーブルに遷移します。

    4-30      174       0 => tun_id=0x80000002 actions=write_metadata:TYPE_NETWORK(0x300000000000002/0xff000000ffffffff),goto_table:TABLE_NETWORK_SRC_CLASSIFIER(20)

Tunnel IDよりパケットは仮想ネットワークID2番ものであることが確認できるので、metadataに`METADATA_TYPE_NETWORK`と2を書き込んで20番テーブルへ遷移します。

    20-40      391       0 => metadata=TYPE_NETWORK(0x300000000000002/0xff000000ffffffff) actions=goto_table:TABLE_VIRTUAL_SRC(21)
    21-81        5       0 => arp,metadata=TYPE_NETWORK|REMOTE(0x300080000000002/0xff000c00ffffffff) actions=learn(table=41,idle_timeout=36000,priority=35,cookie=0x400000000000002,metadata=0x300040000000002,NXM_OF_ETH_DST[]=NXM_OF_ETH_SRC[],load:NXM_NX_TUN_ID[]->NXM_NX_TUN_ID[],output:NXM_OF_IN_PORT[]),goto_table:TABLE_ROUTE_INGRESS_INTERFACE(30)

20番から21番テーブルへと遷移したのち、MACラーニングを行います。送信元のMACアドレスとパケットが到着したポート番号をflowとして記憶することで、今後送信元のMACアドレスを宛先とするパケットがdatapathに到着した場合、どのポートにパケットを送れば良いのか対処します。MACラーニングにはOpen vSwitchの拡張機能である`learn`アクションを用いています。


    30-00     1223       0 =>  actions=goto_table:TABLE_NETWORK_DST_CLASSIFIER(40)
    40-40      307       0 => metadata=TYPE_NETWORK(0x300000000000002/0xff000000ffffffff) actions=goto_table:TABLE_VIRTUAL_DST(41)
    41-30       11       0 => dl_dst=ff:ff:ff:ff:ff:ff actions=goto_table:TABLE_FLOOD_SIMULATED(50)

宛先MACアドレスがff:ff:ff:ff:ff:ffなので、関係するポート全てにパケットを送信します。


    50-00        7       0 =>  actions=goto_table:TABLE_FLOOD_LOCAL(51)
    51-01        3       0 => metadata=TYPE_NETWORK(0x300000000000002/0xff000000ffffffff) actions=output:2,goto_table:TABLE_FLOOD_SEGMENT(52)

51番テーブルで2番ポートにパケットを送信しています。2番ポートにはパケットの送信先であるVM5が関連付けられています。これによりVM1から送られたARP REQUESTがVM5に届けられました。

    52-10        6       0 => metadata=REMOTE(0x80000000000/0xc0000000000) actions=drop


またmetadataに別の物理ホストから送られてきたパケットであることを示す`METADATA_FLAG_REMOTE`フラグが立っているため、これ以上の別の物理ホストへのパケット転送は拒否されます。



## Virtual Router

ここではOpenVNetに実装されているVirtual Routerを用いて、仮想ネットワーク2番から3番に対してICMP REQUESTを送信する場合（VM1からVM4）どのようにflowが選択されるかについて見ていきます。

    0-02      221       0 => in_port=2 actions=write_metadata:TYPE_INTERFACE|LOCAL(0x700040000000004/0xff000c00ffffffff),goto_table:TABLE_INTERFACE_EGRESS_CLASSIFIER(15)
    15-40        5       0 => arp,metadata=TYPE_INTERFACE(0x700000000000004/0xff000000ffffffff),dl_src=02:00:00:00:00:01,arp_spa=10.101.0.10,arp_sha=02:00:00:00:00:01 actions=write_metadata:TYPE_NETWORK(0x300000000000002/0xff000000ffffffff),goto_table:TABLE_INTERFACE_EGRESS_FILTER(18)
    18-00      612       0 =>  actions=goto_table:TABLE_NETWORK_SRC_CLASSIFIER(20)
    20-40      369       0 => metadata=TYPE_NETWORK(0x300000000000002/0xff000000ffffffff) actions=goto_table:TABLE_VIRTUAL_SRC(21)
    21-90      432       0 => metadata=LOCAL(0x40000000000/0xc0000000000) actions=goto_table:TABLE_ROUTE_INGRESS_INTERFACE(30)
    30-00      844       0 =>  actions=goto_table:TABLE_NETWORK_DST_CLASSIFIER(40)
    40-40      307       0 => metadata=TYPE_NETWORK(0x300000000000002/0xff000000ffffffff) actions=goto_table:TABLE_VIRTUAL_DST(41)
    41-30       12       0 => dl_dst=ff:ff:ff:ff:ff:ff actions=goto_table:TABLE_FLOOD_SIMULATED(50)

VM1からVM4に向けてARP REQUESTを送信したとします。0番テーブルから41番テーブルまで、選択されるflowは前節で説明したものと変わりありません。

    50-30        1       0 => arp,metadata=TYPE_NETWORK(0x300000000000002/0xff000000ffffffff),arp_tpa=10.101.0.1,arp_op=1,arp_tha=00:00:00:00:00:00 actions=write_metadata:TYPE_INTERFACE(0x70000000000000d/0xff000000ffffffff),goto_table:TABLE_OUT_PORT_INTERFACE_INGRESS(90)

VM4が違うネットワークセグメントに所属するため、初めにVM1が所属するネットワークのゲートウェイにARP REQUESTが送信されます。OpenVNet内部ではゲートウェイに対する仮想的なネットワークインターフェースを用意しており、パケットの宛先がゲートウェイであると判断されると、metadataにそのネットワークインターフェースのIDが書き込まれます。

    90-30        1       0 => arp,metadata=TYPE_INTERFACE(0x70000000000000d/0xff000000ffffffff),arp_op=1 actions=CONTROLLER:65535


90番テーブルでmetadataを読み、仮想ネットワークインターフェース宛てのパケットであると判断されると、OpenFlowコントローラにパケットが送られます。
コントローラではゲートウェイに関するARP REPLYパケットが作成され、VM1に送信されます。


    0-02      221       0 => in_port=2 actions=write_metadata:TYPE_INTERFACE|LOCAL(0x700040000000004/0xff000c00ffffffff),goto_table:TABLE_INTERFACE_EGRESS_CLASSIFIER(15)
    15-40      211       0 => ip,metadata=TYPE_INTERFACE(0x700000000000004/0xff000000ffffffff),dl_src=02:00:00:00:00:01,nw_src=10.101.0.10 actions=write_metadata:TYPE_NETWORK(0x300000000000002/0xff000000ffffffff),goto_table:TABLE_INTERFACE_EGRESS_FILTER(18)
    18-00      612       0 =>  actions=goto_table:TABLE_NETWORK_SRC_CLASSIFIER(20)
    20-40      369       0 => metadata=TYPE_NETWORK(0x300000000000002/0xff000000ffffffff) actions=goto_table:TABLE_VIRTUAL_SRC(21)
    21-90      432       0 => metadata=LOCAL(0x40000000000/0xc0000000000) actions=goto_table:TABLE_ROUTE_INGRESS_INTERFACE(30)
    30-10      126       0 => ip,metadata=TYPE_NETWORK(0x300000000000002/0xff000000ffffffff),dl_dst=02:00:00:00:02:01 actions=write_metadata:TYPE_INTERFACE(0x70000000000000d/0xff000000ffffffff),goto_table:TABLE_ROUTE_INGRESS_TRANSLATION(31)


ARP REPLYを受け取ったVM1が、ゲートウェイにICMP REQUESTパケットを送信します。



    31-00      252       0 =>  actions=goto_table:TABLE_ROUTE_LINK_INGRESS(32)
    32-30      126       0 => ip,metadata=TYPE_INTERFACE(0x70000000000000d/0xff000000ffffffff),nw_src=10.101.0.0/24 actions=write_metadata:TYPE_ROUTE_LINK|REFLECTION(0x602000000000001/0xff020000ffffffff),goto_table:TABLE_ROUTE_LINK_EGRESS(33)


ゲートウェイに届いたパケットはVirtual Routerによって処理されます。

OpenVNetではルーティングの設定に、routeとroute linkというデータを用いています。
routeおよびroute linkに関するデータベースのエントリは下記を参照してください。


    mysql> select * from mac_addresses where id=25;
    +----+----------+---------------+---------------------+---------------------+
    | id | uuid     | mac_address   | created_at          | updated_at          |
    +----+----------+---------------+---------------------+---------------------+
    | 25 | jfdukjzw | 2199291691009 | 2013-12-26 08:30:48 | 2013-12-26 08:30:48 |
    +----+----------+---------------+---------------------+---------------------+
    1 row in set (0.00 sec)

    mysql> select * from route_links;
    +----+------+----------------+---------------------+---------------------+
    | id | uuid | mac_address_id | created_at          | updated_at          |
    +----+------+----------------+---------------------+---------------------+
    |  1 | 1    |             25 | 2013-12-26 08:30:48 | 2013-12-26 08:30:48 |
    +----+------+----------------+---------------------+---------------------+
    1 row in set (0.00 sec)

    mysql> select * from routes;
    +----+------+--------------+---------------+------------+------------+--------------+-------------+---------+--------+---------------------+---------------------+
    | id | uuid | interface_id | route_link_id | route_type | network_id | ipv4_network | ipv4_prefix | ingress | egress | created_at          | updated_at          |
    +----+------+--------------+---------------+------------+------------+--------------+-------------+---------+--------+---------------------+---------------------+
    |  1 | 1    |           13 |             1 | gateway    |          2 |    174391296 |          24 |       1 |      1 | 2013-12-26 08:30:48 | 2013-12-26 08:30:48 |
    |  2 | 2    |           14 |             1 | gateway    |          3 |    174456832 |          24 |       1 |      1 | 2013-12-26 08:30:48 | 2013-12-26 08:30:48 |
    +----+------+--------------+---------------+------------+------------+--------------+-------------+---------+--------+---------------------+---------------------+
    2 rows in set (0.00 sec)


routeはネットワークのゲートウェイに関する情報を保持しています。
route linkを指定することで、あるネットワークから別のネットワークへのルーティングを可能にします。
各route linkにそれぞれMACアドレスが関連付けられており、フローによってパケットが処理される中で、どのroute linkが指定されているのか識別するために用いられます。



    33-30      126       0 => ip,metadata=TYPE_ROUTE_LINK(0x600000000000001/0xff000000ffffffff),nw_dst=10.102.0.0/24 actions=write_metadata:TYPE_INTERFACE(0x70000000000000e/0xff000000ffffffff),goto_table:TABLE_ROUTE_EGRESS_TRANSLATION(36)


送信先ネットワークが 10.102.0.0/24（仮想ネットワーク3番）であるため、仮想ネットワーク3番のゲートウェイにパケットを送ります。

    36-00      252       0 =>  actions=goto_table:TABLE_ROUTE_EGRESS_INTERFACE(37)
    37-20      126       0 => metadata=TYPE_INTERFACE(0x70000000000000e/0xff000000ffffffff) actions=set_field:02:00:00:00:02:02->eth_src,write_metadata:TYPE_NETWORK(0x300000000000003/0xff000000ffffffff),goto_table:TABLE_ARP_TABLE(38)
    38-00      130       0 =>  actions=goto_table:TABLE_ARP_LOOKUP(39)
    39-25       23    3600 => ip,metadata=TYPE_NETWORK(0x300000000000003/0xff000000ffffffff),nw_dst=10.102.0.11 actions=set_field:02:00:00:00:00:04->eth_dst,write_metadata:0x8000000280000003,goto_table:TABLE_LOOKUP_DP_NW_TO_DP_NETWORK(70)


ゲートウェイでは送信先IPアドレスを確認し、宛先MACアドレスを書き換えています。


    70-01       23       0 => metadata=0x8000000280000003 actions=write_metadata:0xb02000000000006,goto_table:TABLE_OUTPUT_DP_NETWORK_DST(80)
    80-01       23       0 => metadata=TYPE_DP_NETWORK|REFLECTION(0xb02000000000006/0xff020000ffffffff) actions=set_field:0x80000003->tun_id,write_metadata:0x8000000380000002,goto_table:TABLE_OUTPUT_DP_NETWORK_SRC(81)
    81-01       66       0 => metadata=TYPE_ANY|!MAC2MAC|!REFLECTION|!NO_CONTROLLER|!IGNORE_MAC2MAC(0x8000000300000000/0xffffffff00000000) actions=write_metadata:TYPE_ANY|!MAC2MAC|!REFLECTION|!NO_CONTROLLER|!IGNORE_MAC2MAC(0x8000000100000000/0xffffffff00000000),goto_table:TABLE_OUTPUT_DP_OVER_MAC2MAC(85)
    85-02       44       0 => metadata=0x8000000180000002 actions=write_metadata:0x702000000000001,goto_table:TABLE_OUT_PORT_INTERFACE_EGRESS(91)
    91-01      224       0 => metadata=TYPE_INTERFACE(0x700000000000001/0xff000000ffffffff) actions=output:1


host1からhost2に向けてパケットが送信されました。


    0-02      307       0 => in_port=1 actions=write_metadata:TYPE_INTERFACE|REMOTE(0x700080000000002/0xff000c00ffffffff),goto_table:TABLE_INTERFACE_INGRESS_CLASSIFIER(10)
    10-10      126       0 => metadata=TYPE_INTERFACE(0x700000000000002/0xff000000ffffffff) actions=goto_table:TABLE_INTERFACE_INGRESS_MAC(11)
    11-30       64       0 => ip,dl_dst=02:00:00:00:00:04,nw_dst=10.102.0.11 actions=write_metadata:TYPE_ANY|!MAC2MAC|!REFLECTION|!NO_CONTROLLER|!IGNORE_MAC2MAC(0x8000000380000000/0xffffffff80000000),goto_table:TABLE_INTERFACE_INGRESS_NW_IF(12)
    12-01       64       0 => metadata=0x8000000380000002 actions=write_metadata:0x300080000000003,goto_table:TABLE_NETWORK_SRC_CLASSIFIER(20)
    20-40      367       0 => metadata=TYPE_NETWORK(0x300000000000003/0xff000000ffffffff) actions=goto_table:TABLE_VIRTUAL_SRC(21)
    21-45       64       0 => ip,metadata=TYPE_NETWORK(0x300000000000003/0xff000000ffffffff),dl_src=02:00:00:00:02:02 actions=goto_table:TABLE_ROUTE_INGRESS_INTERFACE(30)


host2では、送信されたパケットの宛先IPアドレスおよびMACアドレスを基に、どのネットワークへのパケットか判別し、ネットワークIDをmetadataに書き込みます。


    30-00      828       0 =>  actions=goto_table:TABLE_NETWORK_DST_CLASSIFIER(40)
    40-40      303       0 => metadata=TYPE_NETWORK(0x300000000000003/0xff000000ffffffff) actions=goto_table:TABLE_VIRTUAL_DST(41)
    41-60      211       0 => metadata=TYPE_NETWORK(0x300000000000003/0xff000000ffffffff),dl_dst=02:00:00:00:00:04 actions=write_metadata:TYPE_INTERFACE(0x700000000000007/0xff000000ffffffff),goto_table:TABLE_INTERFACE_INGRESS_FILTER(43)
    43-10      210       0 => metadata=TYPE_INTERFACE(0x700000000000007/0xff000000ffffffff) actions=goto_table:TABLE_OUT_PORT_INTERFACE_INGRESS(90)
    90-10      211       0 => metadata=TYPE_INTERFACE(0x700000000000007/0xff000000ffffffff) actions=output:3


ネットワークIDおよびMACアドレスを基に、どのインターフェースと関連付けられているか決定しパケットを送信します。

