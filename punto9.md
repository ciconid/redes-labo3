apt install openssh-server

systemctl start ssh
systemctl status ssh

---

## Instrucciones para analizar el dump en Wireshark

1. Abre Wireshark y carga el archivo de captura (por ejemplo, `dump-routerE2.pcap`).
2. Para filtrar por protocolo, escribe el nombre del protocolo en la barra de filtros y presiona Enter. Ejemplos:
   - ARP: `arp`
   - TCP: `tcp`
   - IPv4: `ip`
   - DNS: `dns`
   - HTTP: `http`
3. Puedes combinar filtros, por ejemplo, para ver solo tráfico HTTP o DNS:
   - `http || dns`
4. Para ver solo el tráfico entre dos IPs específicas:
   - `ip.src == 172.16.142.2 && ip.dst == 172.18.0.2`
5. Para ver solo paquetes ICMP (ping):
   - `icmp`
6. Haz clic en cualquier paquete para ver el detalle y el recorrido del mismo.
7. Usa el menú "Statistics" para obtener resúmenes, gráficos y conversaciones entre hosts.


---

### Detalles de la información filtrada por cada ejemplo

- **ARP (`arp`)**: Permite ver solicitudes y respuestas de resolución de direcciones IP a direcciones MAC. Es útil para identificar qué dispositivos están solicitando direcciones y posibles problemas de conectividad a nivel de enlace.

- **TCP (`tcp`)**: Muestra solo los paquetes del protocolo TCP. Aquí puedes analizar conexiones, puertos de origen y destino, establecimiento de sesiones (SYN, ACK), retransmisiones y posibles problemas de comunicación a nivel de transporte.

- **IPv4 (`ip`)**: Filtra todo el tráfico IP versión 4. Permite observar la comunicación general entre hosts, rutas, fragmentación de paquetes y posibles errores a nivel de red.

- **DNS (`dns`)**: Muestra únicamente consultas y respuestas DNS. Es útil para analizar la resolución de nombres, tiempos de respuesta, errores de resolución y posibles intentos de acceso a dominios sospechosos.

- **HTTP (`http`)**: Permite ver solicitudes y respuestas HTTP. Aquí puedes analizar URLs accedidas, métodos (GET, POST), códigos de estado, cabeceras y contenido transferido, lo que es útil para depuración web y análisis de seguridad.

- **Combinación de filtros (`http || dns`)**: Permite observar simultáneamente tráfico web y de resolución de nombres, facilitando la correlación entre solicitudes DNS y el acceso a servicios web.

- **Tráfico entre dos IPs específicas (`ip.src == 172.16.142.2 && ip.dst == 172.18.0.2`)**: Muestra solo los paquetes enviados desde una IP origen a una IP destino. Es útil para analizar la comunicación directa entre dos hosts, identificar problemas o verificar el flujo de datos entre ellos.

- **ICMP (`icmp`)**: Filtra mensajes ICMP, como los usados por el comando ping. Permite ver solicitudes y respuestas de eco, mensajes de error y diagnósticos de conectividad a nivel de red.

En todos los casos, al seleccionar un paquete puedes ver detalles como direcciones MAC, IP, puertos, flags, payload y más, dependiendo del protocolo filtrado.

---

**Consejo:** Puedes guardar los filtros más usados para reutilizarlos rápidamente en futuras sesiones.