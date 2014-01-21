# Security Groups

## Summary

Security groups are OpenVNet's built in firewall. You can create groups and then place interfaces in them.

Users are able to write firewall rules into security groups. These will accept IPv4 traffic depending on source address, protocol and destination port. Any traffic that doesn't match any of the rules will be dropped.

## Rules

Here are a couple examples showing the syntax that security group rules use:

* tcp:22:10.1.0.0/24

This rule accepts all tcp traffic on port 22 coming from any IPv4 address in the subnet 10.1.0.0/24.

* udp:53:192.168.1.100

This rule accepts only udp traffic on port 53 that comes from IPv4 address 192.168.1.100.

* icmp:-1:0.0.0.0

This rule accepts all icmp traffic from any IPv4 address. The '-1' is just a placeholder since icmp doesn't have ports. You could write whatever you want between the colons.

You can add multiple rules to a security group. They are separated by line breaks.

    icmp:-1:0.0.0.0
    tcp:22:10.1.0.0/24
    udp:53:192.168.1.100

If we have security group 'sg-test' with the above rules, all three rules would be applied for all interfaces in 'sg-test'.

## Connection tracking

One problem that arises when using security groups is that Open vSwitch is stateless. It doesn't track the tcp connections that interfaces have open. What that means is that interfaces will be able to make tcp connection to the outside world, but their reply packets are going to be dropped.

We use a very primitive form of connection tracking to solve this. We don't *really* track tcp connections that the interfaces have open. We just open up a port for reply packets to come through.

For example an interface sends out a new tcp packet from port 45678 to 192.168.4.45 on port 222, then we make add a flow to the **INGRESS_FILTER** table that accepts tcp traffic from 192.168.4.45:222 to 45678. This flow will be automatically deleted when no more packets pass through it for a certain amount of time. The same is done for UDP packets.

## Under the hood

There are three flow tables related to security groups.

* TABLE_INTERFACE_EGRESS_FILTER

All outgoing packets traverse this table. For interfaces that have security groups enabled, catch flows are installed here. These catch flows look like this:

    18-20        0       0 => CONNECTION(0x1)[0x1]     tcp,dl_src=00:18:51:e5:33:66 actions=CONTROLLER:65535
    18-20        0       0 => CONNECTION(0x1)[0x1]     udp,dl_src=00:18:51:e5:33:66 actions=CONTROLLER:65535

These flows catch any outgoing tcp/udp packets and send them to the controller so we can create connection tracking flows for them. Once an outgoing connection has been caught, a flow is created to make sure packets from the same connection aren't sent to the controller any more. For example, an ssh connection from 10.0.0.10 to 10.0.0.11:22 will create this flow:

    18-21        4     550 => CONNECTION(0x1)[0x2]     tcp,dl_src=00:18:51:e5:33:66,nw_src=10.0.0.10,nw_dst=10.0.0.11,tp_src=49617,tp_dst=22 actions=goto_table:TABLE_NETWORK_SRC_CLASSIFIER(20)

At this moment only connection tracking stuff is handled in this table. There is currently no implementation for filtering outgoing traffic. Therefore all traffic that doesn't match any of the flows in this table is sent on through the rest of OpenVNet's flow tables.

* TABLE_INTERFACE_INGRESS_FILTER

All incoming packets traverse this table. All security group rules are converted to flows in this table. For example the rule 'tcp:222:0.0.0.0' will convert to this flow:

    43-10        0       0 => FILTER(0x4)[0x12]        tcp,metadata=TYPE_INTERFACE(0x1),tp_dst=222 actions=goto_table:TABLE_OUT_PORT_INTERFACE_INGRESS(90)

When interfaces aren't in any security groups, a flow is created for them that accepts all traffic. This is likely to change in the future. We're probably going to implement it in such a way that interfaces without security groups enabled bypass this table.

Packets that don't match any flows in this table will go on to *TABLE_INTERFACE_INGRESS_FILTER_LOOKUP*.

* TABLE_INTERFACE_INGRESS_FILTER_LOOKUP

When an outgoing packet is caught in *TABLE_INTERFACE_EGRESS_FILTER*, a connection tracking flow will be made in this table. For the same ssh connection from 10.0.0.10 to 10.0.0.11:22 that we discussed above, this flow will be created:

    44-10        0     600 => CONNECTION(0x1)[0x2]     tcp,metadata=TYPE_INTERFACE(0x1),dl_dst=00:18:51:e5:33:66,nw_src=10.0.0.11,nw_dst=10.0.0.10,tp_src=22,tp_dst=49617 actions=goto_table:TABLE_OUT_PORT_INTERFACE_INGRESS(90)

Any traffic that doesn't match any flows in this table will be dropped.

## Planned features

### Isolation

Interfaces in the same security group will accept all IPv4 traffic from each other.

### Reference

This is a feature that we're currently working on. It's available in Wakame-vdc's Netfilter based security groups but not yet in OpenVNet's security groups. It allows you to write another security group's uuid in a rule instead of an ip address. When doing so, the rule will be applied for the ip address of every interface in that group.

Say you have these security groups:

    sg-a: <whatever rule you want>
    sg-b: udp:53:sg-a

and these interfaces:

    if-a: 192.168.2.1, sg-a
    if-b: 192.168.2.2, sg-a
    if-c: 192.168.2.3, sg-b

This means that if-c will accept udp traffic on port 53 from all interfaces in sg-a. This is essentially the same as writing:

    sg-b: udp:53:192.168.2.1
          udp:53:192.168.2.2

The only difference is that with the former way of writing, sg-b's rules will be automatically updated every time another interface is added to or removed from group sg-a.

