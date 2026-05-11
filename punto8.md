# Punto 8: Dump de paquetes en routerE2 durante pruebas desde Workstation 1

## Objetivo
Capturar el tráfico que pasa por routerE2 mientras se realizan pruebas de conectividad desde Workstation 1.

## Pasos

### 1. En routerE2, inicia la captura de paquetes
Puedes usar `tcpdump` para capturar el tráfico en la interfaz conectada a router3 (por ejemplo, eth0 o la que corresponda):

```
sudo tcpdump -i eth0 -w dump-routerE2.pcap
```
- Cambia `eth0` por la interfaz correcta si es necesario.
- El archivo `dump-routerE2.pcap` guardará los paquetes capturados.

### 2. Desde Workstation 1, realiza las siguientes acciones:

a) Ejecuta un ping desde Workstation 1 a la IP del routerInternet en la red de borde (por ejemplo, 172.18.0.2):
```
ping 172.18.0.2
```

b) Ejecuta un traceroute a la interfaz con IP 172.18.0.2 del routerInternet:
```
traceroute 172.18.0.2
```

c) Visita un sitio web en Internet (por ejemplo, usando w3m):
```
w3m https://duckduckgo.com
```

### 3. Detén la captura en routerE2
Presiona `Ctrl+C` en la terminal donde corre tcpdump para finalizar la captura.

El archivo `dump-routerE2.pcap` estará listo para ser analizado en el siguiente punto.

---

**Nota:** Si necesitas filtrar por protocolos específicos (ARP, TCP, IPv4, DNS, HTTP), puedes hacerlo luego en Wireshark o usando opciones de tcpdump.