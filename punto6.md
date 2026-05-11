# Punto 6: Configuración de la placa de red y DNS en Workstation 1

## 1. Configuración de la placa de red

Supongamos que Workstation 1 (WS1) está en la red8 (172.16.142.0/23) y su IP será 172.16.142.2/23. El gateway será la IP del router conectado a esa red (por ejemplo, 172.16.142.1).

Archivo `/etc/systemd/network/eth0.network` en WS1:

```
[Match]
Name=eth0

[Network]
Address=172.16.142.2/23
Gateway=172.16.142.1
DNS=8.8.8.8
```

- `Address`: IP de WS1.
- `Gateway`: IP del router de la red8.
- `DNS`: Servidor DNS alcanzable (puedes usar 8.8.8.8 de Google, o el que indique tu consigna o topología).

## 2. Reiniciar el servicio de red

Para aplicar los cambios:
```
sudo systemctl restart systemd-networkd
```

## 3. Verificar la configuración

- Verifica la IP y gateway:
  ```
  ip a
  ip route
  ```
- Verifica el DNS:
  ```
  resolvectl status
  cat /etc/resolv.conf
  ```
- Prueba la conectividad:
  ```
  ping 8.8.8.8
  ping google.com
  ```

---

Si necesitas usar un DNS interno, reemplaza 8.8.8.8 por la IP del servidor DNS de tu red.

---

## Notas sobre NAT con nftables

Si tu sistema usa nftables en vez de iptables, puedes hacer NAT así:

1. Crea la tabla y cadena NAT si no existen:
   ```
   sudo nft add table ip nat
   sudo nft add chain ip nat POSTROUTING { type nat hook postrouting priority 100 \; }
   ```
2. Agrega la regla de masquerade (reemplaza eth2 por tu interfaz de salida):
   ```
   sudo nft add rule ip nat POSTROUTING oifname "eth2" masquerade
   ```
3. Para ver las reglas activas:
   ```
   sudo nft list ruleset
   ```

Estas reglas permiten que los dispositivos internos salgan a Internet a través del router que hace NAT.

---

Para salir a internet tuve que usar NAT Masquerade

NAT (Masquerade):
El router-internet debe hacer NAT (masquerade) para que los paquetes de la red interna puedan salir a Internet.
En router-internet, ejecuta:

```
iptables -t nat -A POSTROUTING -o eth2 -j MASQUERADE
```

No son persistentes! Para hacerlas persistentes usar:

sudo apt install iptables-persistent
sudo netfilter-persistent save

o 

sudo iptables-save > /etc/iptables/rules.v4