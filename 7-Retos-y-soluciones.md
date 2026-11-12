# 7. Retos y soluciones

| Reto | Causa | Solución |
|---|---|---|
| Puertos seriales con nombres distintos a los del plan | Los módulos WIC-2T usan `Se0/2/x` y `Se0/3/x` | Identifiqué los enlaces con `show cdp neighbors` y reasigné las IP según el mapa real |
| Troncales en puertos equivocados | Los switches usan `Gi0/1-2` para los trunks | Reconfiguré con `interface range` y limpié los puertos de acceso |
| Fa0/0 y Fa0/1 de R1_BOG invertidos | El cableado no coincidía con el plan | Eliminé las subinterfaces viejas y las reapliqué en el puerto correcto (`Fa0/1` hacia SW1, `Fa0/0` hacia la DMZ) |
| El túnel GRE no transportaba IPv6 | Limitación de PT (`output never`) | Usé `tunnel mode ipv6ip` (6in4) |
| `permit 41` inválido en la ACL de IPsec | Sintaxis no soportada en PT | `permit ip host … host …` entre los dos extremos del túnel |
| MLSW sin EIGRPv6 | Limitación del 3560 en PT | Rutas estáticas IPv6 hacia MAD |
| *Native VLAN mismatch* en la consola | Trunks con VLAN nativa distinta en los dos extremos | Unifiqué la nativa (99 en BOG, 199 en MAD) en ambos extremos |
| Sin relay DHCPv6 | Limitación de PT | Pools DHCPv6 en `DHCP_Server` y direcciones estáticas en los PC |
| DNS por IPv6 en los PC | El campo IPv4 de *IP Configuration* rechaza IPv6 | Configuré la dirección y el DNS de forma estática en IPv6 |
| Comandos SNMP avanzados rechazados | PT solo acepta `snmp-server community` | Comunidades simples y filtrado con ACL |
| MIB Browser: *invalid OID* y *bad value* | OID por nombre y tipo BITS | OID numérico y tipo OctetString; comunidad por PC en *Advanced* |
| `crypto key generate rsa modulus 1024` inválido | Sintaxis de PT | Generación interactiva con 1024 bits |
| Tracker mostrando una versión vieja | El script anterior seguía ejecutándose | Detuve el proceso, reemplacé el script y lo ejecuté de nuevo en el orden Relay → PC7 → PC4 |