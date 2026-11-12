# 6. Resultados y análisis

Cada punto es literal de la sección *Resultados y Análisis* del enunciado.

### Punto 1: Responda cada pregunta guía del diseño estructurado propuesta en clase y documente todo el proceso de desarrollo del esquema de direccionamiento IPv4-IPv6 propuesto por su equipo y diligencie las tablas de Subneteo y direccionamiento de la red empresarial.
**Respuesta:** Documenté el proceso en la [página 2](2-Topologia-y-direccionamiento). Empecé con los requisitos de cada VLAN y sede. Después asigné un `/48` por sede y un `/64` por subred, porque SLAAC exige `/64`. Para el ISP usé VLSM con `/30`, que deja libre el bloque `86.106.77.28/30` en adelante para crecer. Las tablas de subneteo y direccionamiento están en las secciones 2.2 y 2.3.

### Punto 2: Describa el proceso de montaje, configuración y validación de los protocolos y servicios de red requeridos para el correcto funcionamiento de la topología de red.
**Respuesta:** Monté la topología en Packet Tracer y configuré las capas en orden, de la 2 a la aplicación, según la [página 3](3-Configuracion-por-capas). Después de cada fase verifiqué con `show` y pruebas de conectividad antes de pasar a la siguiente. El orden permitió aislar errores: por ejemplo, el problema de las subinterfaces de R1_BOG apareció en la fase 3.2 y no en la fase de servicios.

### Punto 3: Evalúe el flujo bidireccional de datos generado por la solución seguimiento y localización remota de los empleados dentro de las instalaciones de la empresa desde la aplicación "Tracker App", pasando por la "Tracker Replay" y finalizando, en la aplicación "Tracker Dashboard". Justifique su análisis utilizando capturas con el simulador y los filtros de paquetes de Cisco Packet Tracer.
**Respuesta:** El flujo de ida es: la Tracker App en PC4 genera cada segundo una trama con el ID del beacon, la posición (X, Y) y el estado de actividad, y la envía por TCP al Relay en el puerto 5000. El Relay la reenvía al Dashboard en PC7 por el puerto 6000. El flujo de vuelta lleva las alertas desde el Dashboard al Relay, que las publica en la web. Probé el flujo completo con las consolas de las tres aplicaciones y comprobé que la alerta se dispara después de 60 s en la zona restringida.

📸 Captura en Simulation con filtro TCP en el puerto 5000
📸 Captura en Simulation con filtro TCP en el puerto 6000

### Punto 4: Explique el flujo bidireccional de mensajes SNMP intercambiados entre los dispositivos gestionados desde las diferentes Intranets al utilizar capacidades "get" y "set" sobre una variable MIB de su elección. Justifique su análisis utilizando capturas con el simulador y los filtros de paquetes de Cisco Packet Tracer.
**Respuesta:** Usé la variable `sysName.0` (OID numérico). Desde PC2 (BOG) el MIB Browser envía un GET al agente de `2001:1200:EA11:20::1`, y el router responde con el nombre del equipo. El SET se hace con tipo OctetString; con BITS, PT devolvía *Bad value*. Desde PC6 (MAD) el flujo es igual hacia el MLSW. Desde un PC guest, el mensaje SNMP es bloqueado por la ACL y el MIB Browser muestra timeout. La respuesta regresa por el mismo camino que la solicitud.

📸 Captura en Simulation con filtro SNMP: GET y respuesta
📸 Captura en Simulation con filtro SNMP: SET y respuesta
📸 Captura del intento bloqueado desde guest