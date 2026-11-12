# 5. Preguntas guía

Cada pregunta es literal del hint o de la sección *Procedimiento* del enunciado.

### Pregunta 1: Desarrolle un esquema de direccionamiento IPv6 e IPv4 basado en los requerimientos de red para la topología propuesta.
**Respuesta:** Usé una guía de diseño estructurado: un `/48` por sede (BOG `EA11::/48`, MAD `EB21::/48`) y un `/64` por VLAN y por la DMZ, porque SLAAC exige `/64`. Para IPv4 usé `86.106.77.0/24` con enlaces `/30`, que solo necesitan dos direcciones útiles. El valor de X = 1 e Y = 77 viene de la tabla de Anexos de LA#2. Las tablas completas están en la [página 2](2-Topologia-y-direccionamiento).
**Evidencia:** tablas de la página 2.

### Pregunta 2: ¿Qué método(s) de asignación se debe(n) configurar? ¿En qué terminales se deben configurar los servicios requeridos?
**Respuesta:** Usé direcciones estáticas en routers, switches, servidores e impresoras, porque deben ser predecibles para las ACL, el DNS y SNMP. En los PC configuré la dirección IPv6 estática y el DNS estático en *IP Configuration*. Los pools DHCPv6 los creé en `DHCP_Server`, uno por VLAN. El relay DHCPv6 no funcionó en PT, así que no lo usé.
**Evidencia:** 📸 `ipconfig` de un PC; configuración de `DHCP_Server` en *Services → DHCPv6*.

### Pregunta 3: ¿Qué servicio de red se debe configurar? La página web alojada en el Servidor Web debe ser personalizada. El nombre de dominio es gestionado por el servidor DNS.
**Respuesta:** Configuré DNS con registros AAAA para `ah.net` y `www.ah.net`, que apuntan al Web Server (`2001:1200:EC11:1::10`). Además configuré HTTP y HTTPS en el Web Server y personalicé la página `index.html`. Para filtrar el acceso usé ACL IPv6 (ver la pregunta 4).
**Evidencia:** 📸 navegador con `http://ah.net` y `https://ah.net`.

### Pregunta 4: Hint. Access Lists. ¿Dónde se deben ubicar los ACLs?
**Respuesta:** Las ACL van en la entrada (`in`) de las interfaces más cercanas al origen: las subinterfaces de R1_BOG (BOG) y las SVI del MLSW (MAD). Así el tráfico denegado no cruza la red ni el túnel. Cada ACL termina en `permit ipv6 any any` para no bloquear Neighbor Discovery.
**Evidencia:** 📸 `show ipv6 access-list` con contadores.

### Pregunta 5: Hint. Enlace "Trunks", IEEE 802.1q. ¿En qué interfaces se deben configurar OSPF o EIGRP (no RIP), OSPFv2 o EIGRPv6 (no RIPng), y redistribución entre protocolos? Analice los requerimientos de red.
**Respuesta:** Los trunks 802.1Q van en `Gi0/1-2` de los switches y en la subinterfaz nativa de R1_BOG. EIGRP AS 1 corre en los enlaces superiores del ISP y OSPFv2 en el área 0 del triángulo inferior. La redistribución mutua va en ISP_BOG, ISP_FL e ISP_ESP. EIGRPv6 AS 101 corre entre R1_BOG y R2_ESP sobre el túnel, porque el MLSW de PT no lo soporta y ahí usé rutas estáticas.
**Evidencia:** 📸 `show ip route` de ISP_BOG; 📸 `show ipv6 route` de R1_BOG.

### Pregunta 6: ¿Qué servicio(s) de migración se debe(n) implementar para permitir el acceso al servidor Web instalado en el DMZ configurado completamente en IPv6? ¿Qué servicios se deben configurar para tener una comunicación segura entre las Intranets? Evalúe y configure.
**Respuesta:** Para migrar IPv6 sobre IPv4 usé un túnel 6in4 (`tunnel mode ipv6ip`) entre R1_BOG y R2_ESP. Para la comunicación segura entre intranets usé IPsec (ISAKMP con AES-256, SHA y grupo 2, y transform-set `esp-aes 256 esp-sha-hmac`). El túnel se usó en lugar de GRE porque GRE no transportó IPv6 en mi PT.
**Evidencia:** 📸 `show crypto isakmp sa`; 📸 `show crypto ipsec sa`; 📸 ping por el túnel.

### Pregunta 7: Hint. Tunneling VPN con IPsec. ¿Dónde se deben configurar?
**Respuesta:** En los extremos del túnel, R1_BOG y R2_ESP. El `crypto map` se aplicó en la interfaz física `Serial0/2/0`, no en el túnel. La interfaz `Tunnel0` solo lleva la configuración IPv6 y el tipo de túnel.
**Evidencia:** 📸 `show running-config` de R1_BOG (sección de `crypto map`).

### Pregunta 8: Nota. ¿Qué servicio debe configurar para denegar el uso de SNMP a las demás VLANs?
**Respuesta:** Usé ACL IPv6 con `deny udp … eq 161` y `deny udp … eq 162` para las VLAN guest y servidores/impresoras, en las mismas interfaces donde van los filtros web. Solo las VLAN internal llegan a los agentes SNMP.
**Evidencia:** 📸 MIB Browser con timeout desde PC1 o PC5.

### Pregunta 9: Si requiere algún servicio adicional para el funcionamiento correcto de la red empresarial, presente y justifique el servicio requerido.
**Respuesta:** Elegí SSH. Cifra la administración remota, a diferencia de Telnet. Usa autenticación local con usuario y clave secreta. Complementa SNMP (que gestiona) e IPsec (que protege el tránsito entre sedes).
**Evidencia:** 📸 `show ip ssh`; 📸 sesión SSH abierta.

### Pregunta 10: Desarrolle una solución "Employee Tracker" (software) orientada al seguimiento y localización remota de los empleados. Hint. Pestaña "Programming".
**Respuesta:** Implementé tres componentes en Programming: la App en PC4 (BOG), el Relay en el Tracker Server (DMZ) y el Dashboard en PC7 (MAD). Todos se comunican por sockets TCP: la App envía al Relay por el puerto 5000 y el Relay reenvía al Dashboard por el puerto 6000. Las alertas regresan al Relay y se publican en la web `http://tracker.ah.net`.
**Evidencia:** 📸 consolas de las tres apps; 📸 página web con alerta.

### Pregunta 11: Documente las configuraciones de los routers y switches en un archivo .txt. Hint. Exportar show running-config.
**Respuesta:** Exporté `show running-config` de cada equipo a un archivo `.txt`, sin claves reales. Los archivos están en la [página 12](12-Anexos).
**Evidencia:** archivos `.txt` en `/configs/`.