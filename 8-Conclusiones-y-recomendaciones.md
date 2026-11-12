# 8. Conclusiones y recomendaciones

## Conclusiones
1. Logré una red de dos sedes con intranets IPv6, DMZ, núcleo IPv4 y un túnel cifrado entre ellas. Todas las pruebas de la [página 4](4-Verificacion-y-resultados) pasaron en mi versión de PT.
2. Aprendí que IPv6 en transición exige un plan de direccionamiento jerárquico: un `/48` por sede y un `/64` por subred son la base que permite SLAAC, ACL y el túnel sin ambigüedades.
3. La seguridad por capas funcionó: IPsec protege el tránsito entre sedes, las ACL limitan el acceso web y SNMP por VLAN, y SSH protege la administración remota.
4. Verificar cada fase antes de avanzar fue lo que más ahorró tiempo. Los errores quedaron aislados en una capa y no se mezclaron con otros.

## Limitaciones de Packet Tracer
- El 3560 de PT no soporta `ipv6 router eigrp`, así que usé rutas estáticas en MAD.
- El relay DHCPv6 no funcionó, por lo que los PC quedaron con direcciones estáticas.
- GRE no transporta IPv6 en mi versión de PT, por eso usé `ipv6ip`.
- SNMP en PT es básico: sin ACL en la comunidad, sin `location` ni `contact`, y el Set requiere tipo OctetString.
- La clave RSA solo se genera de forma interactiva y con 1024 bits.
- Las figuras del enunciado mencionan 3560 y 3650; usé el 3560 que trae PT.

## Recomendaciones
- Automatizar la configuración con plantillas por equipo, para evitar errores de copia.
- Usar SNMPv3 con autenticación y cifrado, en lugar de comunidades en texto plano.
- Usar AAA para centralizar la autenticación administrativa en lugar de usuarios locales.
- Usar certificados reales en HTTPS, en lugar de la configuración por defecto.
- Centralizar el monitoreo y validar en hardware real lo que PT simplifica.