configuring up until deliverable 3 was standard, in order to configure NAT and DNS forwarding on vyos I used the commands:
`set nat source rule 10 description "NAT FROM DMZ to WAN"
set nat source rule 10 outbound-interface name eth0
set nat source rule 10 source address 172.16.50.0/29
set nat source rule 10 translation address masquerade`

things to remember:
1: configure [work] commit save (necessary to change vyos settings
2:in order to change the password of a user you need to use this command
set system login user <name> authentication plaintext-password <password>
3: remote logging
set system syslog remote <ip> facility authprive level info
