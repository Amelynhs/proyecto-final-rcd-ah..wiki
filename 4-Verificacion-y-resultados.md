# 4. Verificación y resultados

Una fila por prueba. Solo incluyo lo que probé en mi Packet Tracer.

| # | Prueba | Comando / acción | Resultado esperado | Resultado obtenido |
|---|---|---|---|---|---|
| 1 | Troncales y VLAN | `show interfaces trunk` | Native 99/199 y VLAN permitidas | ✅ | 
| 2 | Vecinos ISP | `show ip eigrp neighbors` / `show ip ospf neighbor` | Todos arriba | ✅ |
| 3 | Túnel | `ping 2001:1200:EC11:100::2` | Responde | ✅ |
| 4 | IPsec activo | `show crypto ipsec sa` | Contadores crecen | ✅ | 
| 5 | BOG → DMZ | ping/web desde PC2 | Responde | ✅ | 
| 6 | MAD → DMZ | ping/web desde PC6 | Responde | ✅ | 
| 7 | Web internal | HTTPS desde PC2 y PC6 | Abre | ✅ | 
| 8 | Web guest | HTTP sí / HTTPS no desde PC1 y PC5 | Según ACL | ✅ | 
| 9 | SNMP Get/Set BOG | MIB Browser desde PC2 | Valor devuelto | ✅ | 
| 10 | SNMP desde guest | MIB Browser desde PC1/PC5 | Timeout | ✅ | 
| 11 | SNMP MAD | MIB Browser desde PC6 | Valor devuelto | ✅ | 
| 12 | SSH | cliente SSH desde un PC | Sesión abierta | ✅ | 
| 13 | Telnet | `telnet` | Rechazado | ✅ | 
| 14 | Tracker | consolas + web | Alerta tras 60 s | ✅ | 

Todas las pruebas de la tabla pasaron en la versión de Packet Tracer indicada en la portada.
