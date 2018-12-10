This is only give a idea howto get it work.

For Multicast Routing use mcproxy and for mdns avahi.
So SAT>IP and AirPlay is working.

I did´t a fresh install and then

okpg install mcproxy

rm -f /etc/config/mcproxy
touch /etc/config/mcproxy
uci set mcproxy.mcproxy="mcproxy"
uci set mcproxy.mcproxy.respawn="1"
uci set mcproxy.mcproxy.protocol="IGMPv3"
uci set mcproxy.satip="instance"
uci set mcproxy.satip.name="satip"
uci add_list mcproxy.satip.upstream=„eth0.20“
uci add_list mcproxy.satip.downstream=„br-lan“
uci commit mcproxy

###################
/etc/mcproxy.conf
###################
protocol IGMPv3;

pinstance satip: „br-lan“ ==> „eth0.20“;

########################
/etc/init.d/mcproxy enable
/etc/init.d/mcproxy start

For avahi only the reflector and interfaces are needed

####################
avahi-daemon.conf
####################

allow-interfaces=br-lan,eth0.20
enable-reflector=yes
