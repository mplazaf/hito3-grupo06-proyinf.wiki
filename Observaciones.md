| Observación recibida | Quién la emitió | Cómo se resolvió | Dónde quedó reflejado |
|---|---|---|---|

| El `docker-compose.yml` del proyecto base no incluye la configuración `extra_hosts` para `host.docker.internal`, necesaria en Linux para que los contenedores puedan resolver ese nombre y conectarse a MySQL. | Revisión interna del equipo | Se agregó `extra_hosts: ["host.docker.internal:host-gateway"]` a los tres `docker-compose.yml` (`API_EJEMPLO`, `API_TRAMITACION`, `API_VALIDACIONES`). | `docker-compose.yml` de cada API |