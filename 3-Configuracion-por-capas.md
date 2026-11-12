# 3. Configuración por capas

Para cada capa: qué configuré, por qué, los comandos clave y la captura de verificación.
La configuración completa de cada equipo está en la [página 12](12-Anexos).

## 3.1 Capa 2: VLAN, trunks y STP
- Creé VLAN 10/20/30/99 en BOG y 110/120/130/199 en MAD, con `vtp mode transparent`.
- Configuré los trunks en `GigabitEthernet0/1-2` con `switchport trunk native vlan 99` (BOG) o `199` (MAD) y `allowed vlan` limitado a las VLAN del sitio.
- Usé `spanning-tree mode rapid-pvst`. SW1 es raíz primaria en BOG y SW2 secundaria. El MLSW es raíz primaria en MAD.
- Los puertos de acceso van con `switchport mode access` y `spanning-tree portfast`.
<img width="681" height="398" alt="image" src="https://github.com/user-attachments/assets/e14ac5d3-5891-4dee-ac08-4960c415a740" />
<img width="677" height="431" alt="image" src="https://github.com/user-attachments/assets/4462432a-1ec2-40c1-81cb-9461eea2ac4f" />
<img width="683" height="765" alt="image" src="https://github.com/user-attachments/assets/10e16350-b43f-42f0-896d-21e6e3497072" />
<img width="679" height="604" alt="image" src="https://github.com/user-attachments/assets/149b61af-8b43-4054-9844-ce46e3d69786" />

## 3.2 Capa 3 por sede
- **R1_BOG (router-on-a-stick):** subinterfaces `Fa0/1.10`, `.20`, `.30` y `.99` (nativa) con `encapsulation dot1Q`. `Fa0/0` va a la DMZ con `2001:1200:EC11:1::1/64`.
- **MLSW_MAD:** SVI `vlan 110`, `120` y `130` con `ipv6 address` y `ipv6 nd other-config-flag`. `Fa0/1` está en modo `no switchport` hacia R2_ESP con `2001:1200:EB21:1::2/64`.
- **R2_ESP:** `Fa0/0` con `2001:1200:EB21:1::1/64`.

<img width="681" height="597" alt="image" src="https://github.com/user-attachments/assets/485a23ba-934a-4c6c-8f0b-11bb2199fc4d" />
<img width="678" height="492" alt="image" src="https://github.com/user-attachments/assets/a7090516-f973-4c85-943e-56a2db95155f" />
<img width="682" height="486" alt="image" src="https://github.com/user-attachments/assets/0522fd77-aca8-4654-a08d-3e412627b193" />

## 3.3 Núcleo ISP IPv4
- Configuré las interfaces seriales de los cuatro ISP y de R1/R2 con IP `/30` y `clock rate 64000`.
- EIGRP AS 1 corre en los enlaces superiores (L1, L2, L4, L6). OSPF área 0 corre en L3 y L5.
- Hice redistribución mutua en ISP_BOG, ISP_FL e ISP_ESP. Usé la métrica por defecto de EIGRP en la redistribución.
- Rutas por defecto IPv4: R1_BOG → `86.106.77.1` y R2_ESP → `86.106.77.25`.

<img width="634" height="220" alt="image" src="https://github.com/user-attachments/assets/e740bd5d-9a16-4803-a424-054bdc27e78e" />
<img width="630" height="148" alt="image" src="https://github.com/user-attachments/assets/9c11012d-35ca-4e4f-b781-8d07a6324cb6" />
<img width="520" height="106" alt="image" src="https://github.com/user-attachments/assets/ebf1aa35-684f-47dc-906f-e074bd3ef13e" />

## 3.4 Túnel 6in4 + IPsec
- **Túnel:** `interface Tunnel0` con `tunnel mode ipv6ip` entre `86.106.77.2` y `86.106.77.26`. En PT, GRE no transportó IPv6 (la salida fue `output never`), por lo que usé 6in4.
- **ISAKMP:** política 10 con `encryption aes 256`, `hash sha`, `authentication pre-share`, `group 2` y `lifetime 86400`. La clave precompartida está en `[oculta]`.
- **Transform-set:** `TS_GRE esp-aes 256 esp-sha-hmac`.
- **ACL de tráfico interesante:** `permit ip host 86.106.77.2 host 86.106.77.26` (y el inverso en R2_ESP). PT rechazó `permit 41`.
- **Crypto map `CMAP`** aplicado en `Serial0/2/0` de cada router.
- Primero hice ping por el túnel para que IPsec se negociara.

<img width="632" height="130" alt="image" src="https://github.com/user-attachments/assets/25c61430-1357-4674-8d34-7b2d79fc9fc1" />
<img width="678" height="679" alt="image" src="https://github.com/user-attachments/assets/888e42dd-e92a-4e4f-8e34-e03593763fab" />
<img width="633" height="414" alt="image" src="https://github.com/user-attachments/assets/09f3c60a-c943-4bc1-a81f-6c825fe0e8b1" />


## 3.5 Enrutamiento IPv6 entre sedes
- **EIGRPv6 AS 101** entre R1_BOG y R2_ESP, sobre `Tunnel0`, `Loopback0` y las interfaces de la DMZ. Las interfaces de las VLAN de R1_BOG quedaron como `passive-interface`.
- **MLSW_MAD:** sin EIGRPv6, con rutas estáticas. Ruta por defecto `ipv6 route ::/0 2001:1200:EB21:1::1`.
- **R2_ESP:** rutas estáticas hacia `EB21:110::/64`, `EB21:120::/64` y `EB21:130::/64` por `2001:1200:EB21:1::2`.
- **R1_BOG:** ruta estática `2001:1200:EB21::/48` por `2001:1200:EC11:100::2`.

<img width="631" height="510" alt="image" src="https://github.com/user-attachments/assets/ac7fe60b-5487-4136-a261-04e5ce55a5c6" />
<img width="633" height="106" alt="image" src="https://github.com/user-attachments/assets/cbd2c851-9c7b-4f85-ac28-11464a14acd8" />

## 3.6 Servicios
- **Asignación de direcciones:**
  - Servidores, impresoras, routers y switches: estáticos.
  - PC: dirección IPv6 estática y DNS estático, configurados en *IP Configuration*. El relay DHCPv6 no funciona en PT, así que no lo usé.
  - DHCPv6: creé pools por VLAN en `DHCP_Server` con DNS `2001:1200:EC11:1::20` y dominio `ah.net` (ver la nota de [página 7](7-Retos-y-soluciones)).
- **DNS:** Services → DNS → On, con registros AAAA para `ah.net` y `www.ah.net` apuntando a `2001:1200:EC11:1::10`, y para `tracker.ah.net` apuntando a `2001:1200:EC11:1::30`.
- **Web:** HTTP On y HTTPS On en `Web_Server`, con una página personalizada de `ah.net` (nombre del equipo, universidad y fecha).

<img width="684" height="443" alt="image" src="https://github.com/user-attachments/assets/208ed74b-d214-4947-8de4-536e1b3b46e7" />
<img width="678" height="251" alt="image" src="https://github.com/user-attachments/assets/101cb42d-04da-4945-9837-3b076b10c695" />
<img width="685" height="443" alt="image" src="https://github.com/user-attachments/assets/734a842c-c920-4516-b0af-9e8d91ef6837" />
<img width="1361" height="419" alt="image" src="https://github.com/user-attachments/assets/f670f138-267f-4fcc-b336-bb50dff94437" />

## 3.7 ACL IPv6
Las ACL van en la entrada (`in`), cerca del origen: en las subinterfaces de R1_BOG y en las SVI de MLSW_MAD. Todas terminan en `permit ipv6 any any`. Nunca usé `deny ipv6 any any`, porque bloquea Neighbor Discovery.

| Origen | Hacia el Web (`2001:1200:EC11:1::10`) | SNMP (161/162) |
|---|---|---|
| BOG internal (VLAN 20) | solo HTTPS (443) | permitido |
| BOG guest (VLAN 10) | solo HTTP (80) | bloqueado |
| BOG servidores/impresoras (VLAN 30) | sin restricción web | bloqueado |
| MAD internal (VLAN 120) | solo HTTPS (443) | permitido |
| MAD guest (VLAN 110) | solo HTTP (80) | bloqueado |
| MAD servidores/impresoras (VLAN 130) | sin restricción web | bloqueado |

<img width="635" height="201" alt="image" src="https://github.com/user-attachments/assets/296b5876-b408-4af3-930c-01e2855cad91" />

## 3.8 Gestión SNMP
- SNMP v1 con comunidades simples de lectura y escritura. Las comunidades están en `[oculta]`.
- PT solo acepta `snmp-server community`: no admite filtros por ACL, `location` ni `contact`. El filtrado de quién gestiona lo hacen las ACL de la sección 3.7.
- Configuré `snmp-server community` en R1_BOG, MLSW_MAD y R2_ESP.
- Probé con MIB Browser desde PC2 (BOG) y PC6 (MAD) con el OID numérico de `sysName.0`, y usé el tipo OctetString en el Set. Con BITS, PT devolvía *Bad value*.
- La comunidad se configuró en *Advanced* de cada PC.

<img width="678" height="289" alt="image" src="https://github.com/user-attachments/assets/cc3d564e-3842-4589-b8c8-5a462f03a6ae" />
<img width="681" height="484" alt="image" src="https://github.com/user-attachments/assets/a8181611-3610-4793-965a-446b2399bd12" />
<img width="1365" height="587" alt="image" src="https://github.com/user-attachments/assets/d8551ba1-5229-4151-b7c1-c6061bbe1611" />

## 3.9 Servicio adicional: SSH
Configuré `ip domain-name ah.net`, un usuario local con clave secreta `[oculta]`, `crypto key generate rsa` en modo interactivo con 1024 bits, `ip ssh version 2`, `transport input ssh` y `login local`, en R1_BOG, R2_ESP y MLSW_MAD.

**Justificación:** SSH cifra la administración remota, a diferencia de Telnet, que envía las credenciales en texto plano. Además usa autenticación local y complementa SNMP e IPsec: SNMP gestiona, IPsec protege el tránsito entre sedes y SSH protege el acceso administrativo.

<img width="440" height="52" alt="image" src="https://github.com/user-attachments/assets/f084ffea-9251-4245-9bed-ba529ea9c178" />
<img width="679" height="222" alt="image" src="https://github.com/user-attachments/assets/0a61a277-7e9a-43b9-84b9-d8b6ffd37f5a" />
<img width="471" height="77" alt="image" src="https://github.com/user-attachments/assets/8270c533-aaac-4f43-8125-2d870ae581c9" />

## 3.10 Employee Tracker
**Arquitectura:**
- **PC4 (Tracker App, BOG, VLAN 20):** detecta el beacon, genera la posición (X, Y) y el estado de actividad, y envía los datos por TCP al Relay.
- **Tracker Server (Relay, DMZ, `2001:1200:EC11:1::30`):** recibe de la App en el puerto TCP 5000 y reenvía al Dashboard en el puerto TCP 6000. También recibe las alertas del Dashboard y las publica en la web.
- **PC7 (Tracker Dashboard, MAD, VLAN 120):** se conecta al Relay, muestra posición y actividad, y genera alertas.
- **Web:** `http://tracker.ah.net` (HTTP, puerto 80).

**Reglas de la aplicación:**
- Plano de 100 × 100 m. La zona restringida es x ≥ 70 e y ≥ 70.
- Alerta si el beacon permanece más de 60 s en la zona restringida.
- Alerta si el estado cambia de "En reposo" a "Alta actividad".
- Escenario cíclico de 150 s.

**Orden de ejecución:** Relay, luego PC7 (Dashboard) y por último PC4 (App). Antes de ejecutar de nuevo, detuve el script anterior, porque seguía corriendo y mostraba una versión vieja.

<img width="678" height="716" alt="image" src="https://github.com/user-attachments/assets/aea1b3af-df9e-4ed3-81b7-ab060d25cf0a" />
<img width="683" height="731" alt="image" src="https://github.com/user-attachments/assets/2a840a76-8e71-4d4e-b3d0-206ced22e148" />
<img width="679" height="721" alt="image" src="https://github.com/user-attachments/assets/47651999-9ed8-47dc-8d76-1ab909c4d3f8" />
<img width="679" height="638" alt="image" src="https://github.com/user-attachments/assets/e018b617-cb29-48c8-9e53-e5d9c9b24ec3" />
