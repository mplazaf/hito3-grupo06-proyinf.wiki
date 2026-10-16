# Observaciones

## Extra hosts

El `docker-compose.yml` del proyecto base no incluye la configuración `extra_hosts` para `host.docker.internal`, necesaria en Linux para que los contenedores puedan resolver ese nombre y conectarse a MySQL.  Revisión interna del equipo Se agregó `extra_hosts: ["host.docker.internal:host-gateway"]` a los tres `docker-compose.yml` (`API_EJEMPLO`, `API_TRAMITACION`, `API_VALIDACIONES`). | `docker-compose.yml` de cada API 

## Cors

En cada index.js de las raices de las carpetas API se agrega cors,(se ejecuta `npm install cors` antes) , ya que es necesario para trabajar con el frontend y que el navegador. Es por una protección de seguridad que traen los navegadores (no Node, no Express — el navegador mismo), llamada same-origin policy.