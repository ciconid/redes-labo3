# Punto 7: Verificación de conectividad a Internet desde Workstation 1

## a) Acceso a un sitio web desde Workstation 1

1. Abre una terminal en Workstation 1.
2. Usa el navegador en modo CLI que prefieras. Por ejemplo, con `w3m`:
   ```
   w3m https://duckduckgo.com
   ```
   También puedes usar `lynx` o `elinks` si lo prefieres.
3. Si ves la página, la conectividad a Internet funciona.

## b) Verificar que el tráfico sale por el router correspondiente al enlace 2

1. En router3, asegúrate de que la política de enrutamiento esté configurada para que el tráfico de la red8 salga por routerE2 (enlace 2).
2. Desde Workstation 1, ejecuta:
   ```
   traceroute 8.8.8.8
   ```
   o
   ```
   traceroute example.com
   ```
3. Observa la ruta: el primer salto debe ser router3, el segundo routerE2, y luego router-internet. Si ves que el segundo salto es la IP de routerE2, el tráfico está saliendo por el enlace 2.

