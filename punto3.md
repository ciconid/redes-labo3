# Punto 3: Configuración de IPs en Routers

## Contexto
En este laboratorio, se utiliza **LXC/LXD** con instancias de **Debian**, y las configuraciones de red se realizan en los archivos ubicados en `/etc/systemd/network`.

## Pasos para Configurar las IPs

### 1. Identificar las Interfaces de Red
- Usa el comando `ip a` o `ifconfig` para identificar las interfaces disponibles (por ejemplo, `eth0`, `eth1`, etc.).

### 2. Crear o Editar Archivos de Configuración
- Los archivos de configuración de red se encuentran en `/etc/systemd/network`.
- Si no existen, créalos con nombres como `10-eth0.network`.

#### Ejemplo de Configuración para una Interfaz
Supongamos que estás configurando la interfaz `eth0` en un router que conecta la **Red 1** y la **Red 2**:
```ini
[Match]
Name=eth0

[Network]
Address=172.16.138.1/25
#Gateway=172.16.138.129
```
- **`Address`**: La dirección IP asignada a la interfaz.
- **`Gateway`**: La dirección IP del gateway (si aplica).

### 3. Reiniciar el Servicio de Red
- Después de configurar los archivos, reinicia el servicio de red para aplicar los cambios:
```bash
sudo systemctl restart systemd-networkd
```

### 4. Verificar la Configuración
- Usa el comando `ip a` para confirmar que las direcciones IP se han aplicado correctamente.

## Configuración para Múltiples Interfaces
- Si un contenedor tiene varias interfaces (por ejemplo, `eth0` para la **Red 1** y `eth1` para la **Red 2**), crea un archivo `.network` para cada interfaz o incluye ambas configuraciones en un solo archivo.

---

Esta información puede ser utilizada como referencia para configurar las direcciones IP en los routers de este laboratorio.

## Nota sobre la asignación de IPs a switches

No es necesario asignar direcciones IP a los switches, ya que su función principal es conmutar tramas a nivel de capa 2 (enlace de datos) y no requieren una dirección IP para operar en la red. Esto es especialmente importante en el caso de redes punto a punto: si se asigna una de las dos IPs disponibles al switch, uno de los dispositivos finales se quedaría sin dirección IP, imposibilitando la comunicación. Por lo tanto, las direcciones IP deben reservarse únicamente para los dispositivos finales y routers que participen en la comunicación a nivel de red.