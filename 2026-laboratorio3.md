LABORATORIO Nº 3
REDES DE COMPUTADORAS
Licenciatura en Ciencias de la Computación - Primer cuatrimestre de 2026
Departamento de Ciencias e Ingeniería de la Computación - Universidad Nacional del Sur

Subredes y políticas de enrutamiento
1. Dispone de los siguientes conjuntos de direcciones IP para distribuir sobre las redes en la topología:
172.16.138.0/24, 172.16.139.0/24, 172.16.140.0/24, 172.16.141.0/24, 172.16.142.0/24, 172.16.143.0/24

a)
c)
e)
g)

Red 1: 100 equipos
Red 3: 29 equipos
Red 5: enlace punto a punto
Red 7: 509 equipos

b)
d)
f)
h)

Red 2: 96 equipos
Red 4: 50 equipos
Red 6: enlace punto a punto
Red 8: 360 equipos

Aclaración: la cantidad de equipos definida para cada red incluye las direcciones IP que se asignarán
en cada una de las interfaces de los routers.

1

LABORATORIO Nº 3
REDES DE COMPUTADORAS
Licenciatura en Ciencias de la Computación - Primer cuatrimestre de 2026
Departamento de Ciencias e Ingeniería de la Computación - Universidad Nacional del Sur

2. De acuerdo a la cantidad de dispositivos en cada una de las redes realizar un esquema de subnetting
con máscara de longitud variable (Variable Length Subnet Masking).
Para cada una de las subredes determinar:
•
•
•

dirección de red,
dirección de broadcast
rango de direcciones IP asignables.

3. Asignar direcciones a los dispositivos que funcionan como routers. De acuerdo a dicha asignación
configurar las interfaces, verificar la configuración y activarlas.
4. Verificar la conectividad entre equipos vecinos utilizando el comando: ping
5. Configurar las tablas de enrutamiento teniendo en cuenta lo siguiente:
• La ruta por defecto en cada una de las redes debe dirigir el tráfico por el enlace 1.
• Se debe definir en router3 una política de enrutamiento que derive todo el tráfico que proviene
de la red 8 por el enlace 2 y el resto del tráfico por el enlace 1.
• Se debe utilizar agregación de rutas de manera de minimizar la cantidad de entradas en las tablas
de enrutamiento.
6. Configurar la placa de red el equipo Workstation 1 y establecer un DNS alcanzable.
7. En el equipo: Workstation 1 utilizando un navegador en modo CLI debe verificar que:
a) puede visitar un sitio web disponible a través de Internet;
b) que el tráfico sale por el router correspondiente al enlace 2.
8. En el equipo routerE2 debe hacer un dump de paquetes mientras realiza las siguientes acciones desde
el equipo Workstation 1:
a) Ejecutar un ping al gateway que posee el routerInternet.
b) Ejecutar un tracerote a la interface con IP: 172.18.0.2 del routerInternet.
c) Visitar un sitio web en Internet.
9. Instale en su sistema operativo host el programa Wireshark y luego cargue el dump obtenido en el paso
anterior. Analizar los datos obtenidos filtrando por los siguientes protocolos: ARP, TCP, IPv4, DNS
y HTTP.

2



# Topología de red

La red está dividida en dos grandes sectores: una **red interna/LAN** a la izquierda, y una **red de borde/WAN** a la derecha, que conecta hacia Internet.

---

## Sector izquierdo (Red interna)

Hay cuatro routers internos (router1, router2, router3, router4) interconectados mediante switches:

- **router1** conecta a: sw_red1, sw_red2, sw_red3, sw_red6
- **router2** conecta a: sw_red3, sw_red4, sw_red5
- **router3** conecta a: sw_red5 y sw_red31 (con IP 172.31.0.3/29)
- **router4** conecta a: sw_red6, sw_red7, sw_red8
- A **sw_red8** está conectada la **Workstation 1** (única PC visible en la topología)

---

## Sector derecho (Red de borde)

- **sw_red31** conecta a routerE1 (172.31.0.1/29) y routerE2 (172.31.0.2/29), ambos provenientes de router3
- **routerE1** tiene una interfaz hacia **br_enlace1** con IP 172.17.0.1/30
- **routerE2** tiene una interfaz hacia **br_enlace2** con IP 172.18.0.1/30
- **br_enlace1** y **br_enlace2** son bridges/enlaces que conectan hacia **router_Internet**:
  - br_enlace1 → router_Internet: 172.17.0.2/30
  - br_enlace2 → router_Internet: 172.18.0.2/30
- **router_Internet** conecta hacia **lxdbr0** (probablemente un bridge virtual de LXD, que representa la salida a Internet)

---

## Subredes visibles

| Enlace | Subred |
|---|---|
| router3 ↔ sw_red31 | 172.31.0.0/29 |
| sw_red31 ↔ routerE1 | 172.31.0.1/29 |
| sw_red31 ↔ routerE2 | 172.31.0.2/29 |
| routerE1 ↔ br_enlace1 | 172.17.0.0/30 |
| br_enlace1 ↔ router_Internet | 172.17.0.2/30 |
| routerE2 ↔ br_enlace2 | 172.18.0.0/30 |
| br_enlace2 ↔ router_Internet | 172.18.0.2/30 |

---

## Observaciones

La topología sugiere **redundancia en el borde**: hay dos caminos paralelos (routerE1/br_enlace1 y routerE2/br_enlace2) para llegar a router_Internet, lo que permite balanceo de carga o failover.