remember to configure firewall to allow port 514 tcp/udp

uncomment lines
"
module(load="imudp")
input(type="imudp" port="514")

module(load="imtcp")
input(type="imtcp" port="514")
"

client config file
/etc/rsyslog.d/sec350.conf

