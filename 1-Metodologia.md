# 1. Metodología

El trabajo siguió seis etapas en este orden: análisis de requisitos, plan de direccionamiento,
montaje y configuración por capas, verificación después de cada fase, respaldo de versiones
y exportación final de configuraciones.

## 1.1 Análisis de requisitos
Lectura del enunciado y lista de requisitos por servicio: direccionamiento IPv4/IPv6, VLAN y
trunks, enrutamiento, migración IPv6 sobre IPv4 con IPsec, DHCP/DNS/Web, filtrado HTTP/HTTPS,
SNMP, un servicio adicional y la aplicación Employee Tracker.

## 1.2 Plan de direccionamiento
- **IPv4:** `86.106.77.0/24` dividido en enlaces /30 para el núcleo ISP.
- **IPv6:** un `/48` por sede (BOG `2001:1200:EA11::/48`, MAD `2001:1200:EB21::/48`), un `/64` por
  VLAN y para la DMZ, y un `/64` para el túnel. Los valores siguen la guía de diseño con X = 1 e Y = 77.

## 1.3 Montaje por capas
Cada capa se verificó antes de montar la siguiente:
1. **Capa 2:** VLAN, trunks 802.1Q con VLAN nativa, RSTP con raíz en SW1 (BOG) y en el MLSW (MAD).
2. **Capa 3 por sede:** router-on-a-stick en BOG (subinterfaces en R1_BOG) y SVI en el MLSW de MAD.
3. **Núcleo ISP IPv4:** enlaces seriales, EIGRP y OSPF con redistribución mutua en los routers frontera.
4. **Túnel IPv6 sobre IPv4** (`tunnel mode ipv6ip`) y cifrado con IPsec.
5. **Enrutamiento IPv6** entre sedes: EIGRPv6 sobre el túnel y rutas estáticas hacia MAD.
6. **Servicios:** DHCPv6 (pools), DNS con registros AAAA y Web HTTP/HTTPS.
7. **Seguridad:** ACL IPv6 por VLAN, en la entrada, cerca del origen.
8. **Gestión:** SNMP v1 y SSH como servicio adicional.
9. **Aplicación TCP:** Employee Tracker.

## 1.4 Verificación
Después de cada fase revisé las salidas de `show` y ejecuté `ping` y `traceroute`. Luego hice
pruebas funcionales desde los PC: navegador, MIB Browser y cliente SSH.

## 1.5 Respaldo
Guardé el archivo `.pkt` con una versión por fase (`red_v03.pkt`, `red_v04.pkt`…) y ejecuté
`write memory` en cada equipo antes de cada guardado. Al final exporté `show running-config`
de cada equipo.

## 1.6 Por qué este orden
Cada capa depende de la anterior: sin VLAN no hay trunk, sin trunk no hay routing entre
VLAN, y sin routing no hay servicios ni filtros que probar. Verificar capa por capa permite
aislar un error en pocos minutos en lugar de buscarlo en toda la red a la vez.