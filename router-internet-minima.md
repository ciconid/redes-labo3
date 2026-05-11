# Configuración mínima y funcional para router-internet

## eth0.network
[Match]
Name=eth0

[Network]
Address=172.17.0.2/30
Gateway=172.17.0.1

## eth1.network
[Match]
Name=eth1

[Network]
Address=172.18.0.2/30
Gateway=172.18.0.1

## eth2.network (salida a Internet)
[Match]
Name=eth2

[Network]
DHCP=true
