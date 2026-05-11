# Punto 5: Configuración de las Tablas de Enrutamiento

## Requerimientos
- La ruta por defecto en cada una de las redes debe dirigir el tráfico por el enlace 1.
- En router3, se debe definir una política de enrutamiento que derive todo el tráfico proveniente de la red 8 por el enlace 2 y el resto del tráfico por el enlace 1.
- Se debe utilizar agregación de rutas para minimizar la cantidad de entradas en las tablas de enrutamiento.

## 1. Ruta por defecto en cada red
En cada router, la ruta por defecto (`default route`) debe configurarse para que el tráfico salga por el enlace 1. Por ejemplo, en Debian:
```bash
ip route add default via <IP_gateway_enlace1>
```

## 2. Política de enrutamiento en router3
En router3, se debe crear una regla para que todo el tráfico cuyo origen sea la red 8 (172.16.142.0/23) salga por el enlace 2, y el resto por el enlace 1. Esto se puede lograr usando reglas de `ip rule` y tablas de enrutamiento avanzadas:

```bash
# Crear una nueva tabla de enrutamiento (por ejemplo, tabla 200)
echo "200 red8" >> /etc/iproute2/rt_tables

# Agregar una regla para el tráfico de la red 8
ip rule add from 172.16.142.0/23 table red8

# Definir la ruta por defecto para la tabla red8 por el enlace 2
ip route add default via <IP_gateway_enlace2> dev <interfaz_enlace2> table red8

# Ruta por defecto general (enlace 1)
ip route add default via <IP_gateway_enlace1>
```

## 3. Agregación de rutas
Para minimizar la cantidad de entradas en las tablas de enrutamiento, se deben agregar rutas agregadas (supernets) que cubran varias subredes. Por ejemplo, si las redes 1 y 2 están dentro del bloque 172.16.138.0/24, se puede agregar una sola ruta para ese bloque:

```bash
ip route add 172.16.138.0/24 via <IP_gateway_correspondiente>
```

Repetir el proceso para los bloques de las demás redes, según la asignación de subredes realizada en el punto 2.

## Corrección: Ejemplo para WS1 en red8

Supongamos:
- Red8 (WS1 y router3): 172.16.142.0/23
- IP de WS1: 172.16.142.10
- IP de router3 en red8: 172.16.142.1
- IP de router3 en enlace a routerE2: 172.16.139.101
- IP de routerE2 en enlace a router3: 172.16.139.102

### En WS1
Configura el gateway como la IP de router3 en red8:
```
Gateway=172.16.142.1
```

### En router3
- Interfaz hacia red8: 172.16.142.1
- Interfaz hacia routerE2: 172.16.139.101
- Interfaz hacia routerE1: (ejemplo) 172.16.139.97

#### Rutas y reglas avanzadas:
1. Todo el tráfico cuyo origen sea la red8 debe salir por routerE2 (172.16.139.102).
2. El resto del tráfico sale por routerE1 (ruta por defecto).

Ejemplo de configuración en `/etc/systemd/network/10-ethX.network` (hacia routerE2):
```
[Match]
Name=ethX

[Network]
Address=172.16.139.101/30
Gateway=172.16.139.102
```

En `/etc/systemd/network/10-ethY.network` (hacia routerE1):
```
[Match]
Name=ethY

[Network]
Address=172.16.139.97/30
Gateway=172.16.139.98
```

Luego, agrega reglas avanzadas (en un script de arranque o manualmente):
```
echo "200 red8" >> /etc/iproute2/rt_tables
ip rule add from 172.16.142.0/23 table red8
ip route add default via 172.16.139.102 dev ethX table red8
ip route add default via 172.16.139.98 dev ethY
```

### En routerE2
- Interfaz hacia router3: 172.16.139.102
- Debe tener rutas para la red8 apuntando a router3 (172.16.139.101).

---

**No olvides habilitar el reenvío de paquetes en todos los routers:**
```
sysctl -w net.ipv4.ip_forward=1
```
O de forma persistente en `/etc/sysctl.conf`:
```
net.ipv4.ip_forward=1
```

---

**Nota:** Reemplazar `<IP_gateway_enlace1>`, `<IP_gateway_enlace2>`, `<interfaz_enlace2>`, y `<IP_gateway_correspondiente>` por los valores reales de la topología implementada.

## Ejemplo mínimo: Ping de WS1 a router1

### Supuestos
- WS1 está en red8: 172.16.142.0/23
- IP de WS1: 172.16.142.10/23
- IP de router4 en red8: 172.16.142.1/23
- IP de router4 en red1 (hacia router1): 172.16.138.2/25
- IP de router1 en red1: 172.16.138.1/25

### 1. Configuración en WS1
Archivo `/etc/systemd/network/10-eth0.network`:
```
[Match]
Name=eth0

[Network]
Address=172.16.142.10/23
Gateway=172.16.142.1
```

### 2. Configuración en router4
Archivo `/etc/systemd/network/10-eth0.network` (hacia red8):
```
[Match]
Name=eth0

[Network]
Address=172.16.142.1/23
```
Archivo `/etc/systemd/network/10-eth1.network` (hacia red1):
```
[Match]
Name=eth1

[Network]
Address=172.16.138.2/25
Gateway=172.16.138.1
```

### 3. Configuración en router1
Archivo `/etc/systemd/network/10-eth0.network` (hacia red1):
```
[Match]
Name=eth0

[Network]
Address=172.16.138.1/25
```

### 4. Habilitar reenvío de paquetes en router4 y router1
```
sysctl -w net.ipv4.ip_forward=1
```

---

Con esta configuración, WS1 podrá hacer ping a router1 si las conexiones físicas y los nombres de interfaz coinciden. No se requiere ninguna ruta estática adicional si solo se prueba conectividad entre estas tres máquinas y las subredes son correctas.
