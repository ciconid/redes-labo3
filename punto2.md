# Punto 2: Subnetting con Máscara de Longitud Variable

## Descripción y Explicación
La técnica de **Variable Length Subnet Masking (VLSM)** permite dividir un bloque de direcciones IP en subredes de diferentes tamaños, optimizando el uso de las direcciones disponibles. Esto se logra asignando máscaras de subred de longitud variable según las necesidades específicas de cada red. VLSM es especialmente útil en redes donde la cantidad de dispositivos varía significativamente entre subredes, ya que evita el desperdicio de direcciones IP.

En este caso, se utiliza VLSM para asignar direcciones IP a las redes de acuerdo con la cantidad de dispositivos requeridos, asegurando que cada subred tenga suficiente espacio para sus equipos y las interfaces de los routers.

## Redes y Subnetting

### Red 1: 100 equipos
- **Dirección de red:** 172.16.138.0/25
- **Dirección de broadcast:** 172.16.138.127
- **Rango de direcciones IP asignables:** 172.16.138.1 - 172.16.138.126

### Red 2: 96 equipos
- **Dirección de red:** 172.16.138.128/25
- **Dirección de broadcast:** 172.16.138.255
- **Rango de direcciones IP asignables:** 172.16.138.129 - 172.16.138.254

### Red 3: 29 equipos
- **Dirección de red:** 172.16.139.0/27
- **Dirección de broadcast:** 172.16.139.31
- **Rango de direcciones IP asignables:** 172.16.139.1 - 172.16.139.30

### Red 4: 50 equipos
- **Dirección de red:** 172.16.139.32/26
- **Dirección de broadcast:** 172.16.139.95
- **Rango de direcciones IP asignables:** 172.16.139.33 - 172.16.139.94

### Red 5: Enlace punto a punto
- **Dirección de red:** 172.16.139.96/30
- **Dirección de broadcast:** 172.16.139.99
- **Rango de direcciones IP asignables:** 172.16.139.97 - 172.16.139.98

### Red 6: Enlace punto a punto
- **Dirección de red:** 172.16.139.100/30
- **Dirección de broadcast:** 172.16.139.103
- **Rango de direcciones IP asignables:** 172.16.139.101 - 172.16.139.102

### Red 7: 509 equipos
- **Dirección de red:** 172.16.140.0/23
- **Dirección de broadcast:** 172.16.141.255
- **Rango de direcciones IP asignables:** 172.16.140.1 - 172.16.141.254

### Red 8: 360 equipos
- **Dirección de red:** 172.16.142.0/23
- **Dirección de broadcast:** 172.16.143.255
- **Rango de direcciones IP asignables:** 172.16.142.1 - 172.16.143.254