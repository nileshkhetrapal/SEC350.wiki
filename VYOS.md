The firewall for VyOS is powered by Linux Netfilter (more commonly known by it’s user-space utility
“iptables”). Netfilter is one of the most widely adopted and peer-reviewed firewall implementations in
the world. </br>
Firewall policy in VyOS can be applied using two methods: Per-Interface or Zone Policy. This guide will use
the more common per-interface policy. </br>
For per-interface, policy can be applied to an interface in three directions, “in”, “out”, and “local”. For
those familiar with Linux Netfilter it is important not to confuse “in” for the “INPUT” chain of iptables.
The “in” policy is instead applied to traffic received being forwarded through the interface, representing
the “FORWARD” chain in iptables specific to the interface, e.g. “-i” for incoming. Similarly, the “out”
direction is also matched using the “FORWARD” chain but using “-o” for outgoing instead. Finally, the
“local” policy actually represents the “INPUT” chain with the “-i” flag set to the interface being configured.
Firewall rules can reference group objects (implemented using the “ipsets” sub-project of Netfilter). The
group types supported are “network”, “address”, and “port”. The “network” group object is implemented
as a “hash:net” ipset. The “address” group object as “hash:ip”. And the “port” group object as
“bitmap:port”.
Each named policy is implemented as a chain in iptables. </br>
</br>
`configure` </br>
`delete interfaces ethernet eth0 address dhcp` </br>
`set interfaces ethernet eth0 address [address]/[netmask]` </br>
`commit`</br>
`save`</br>
</br>
`# configure`
`# set nat source rule 10 description "NAT FROM DMZ TO WAN"`
`# set nat source rule 10 outbound-interface eth0`
`# set nat source rule 10 source address 172.16.50.0/29`
`# set nat source rule 10 translation address masquerade`
`# commit `
`# save`

`set system host-name fw1-yourname`
