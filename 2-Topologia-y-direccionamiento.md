# 2. Topología y direccionamiento

<img width="776" height="400" alt="image" src="https://github.com/user-attachments/assets/915850ef-aa49-4ed2-92c7-000c3449c81f" />


## 2.1 Equipos

| Equipo | Rol | Sede | Interfaces principales |
|---|---|---|---|
| R1_BOG | Router (2811), router-on-a-stick y frontera de BOG | BOG | Se0/2/0 (WAN), Fa0/0 (DMZ), Fa0/1 (subinterfaces .10/.20/.30/.99) |
| R2_ESP | Router (2811), frontera de MAD | MAD | Se0/2/0 (WAN), Fa0/0 (hacia MLSW) |
| ISP_BOG, ISP_NET, ISP_FL, ISP_ESP | Núcleo ISP IPv4 (2811 con 2 WIC-2T) | ISP | Se0/2/x y Se0/3/x |
| MLSW_MAD | Switch multicapa (3560) | MAD | Fa0/1 (routed hacia R2_ESP), Gi0/1 (SW4), Gi0/2 (SW5), SVI 110/120/130 |
| SW1_Intranet | Switch 2960, raíz STP de BOG | BOG | Gi0/1 (SW2), Gi0/2 (SW3), Fa0/1 (R1_BOG) |
| SW2_Intranet | Switch 2960 | BOG | Gi0/1 (SW1), Gi0/2 (SW3), Fa0/1 DHCP_Server, Fa0/2 PC1, Fa0/3 PC2 |
| SW3_Intranet | Switch 2960 | BOG | Gi0/1 (SW1), Gi0/2 (SW2), Fa0/1 PC3, Fa0/2 PC4, Fa0/3 Printer0, Fa0/4 Printer1 |
| SW_DMZ | Switch 2960 | DMZ | Web_Server, DNS Server, Tracker Server |
| SW4_Intranet | Switch 2960 | MAD | Gi0/1 (MLSW), Gi0/2 (SW5), Fa0/1 Printer2, Fa0/2 PC5, Fa0/3 PC6 |
| SW5_Intranet | Switch 2960 | MAD | Gi0/1 (MLSW), Gi0/2 (SW4), Fa0/1 PC7, Fa0/2 PC8, Fa0/3 Printer3 |
| DHCP_Server, Web_Server, DNS Server, Tracker Server | Servidores (Server-PT) | BOG / DMZ | Ver 2.3 |
| PC1–PC8, Printer0–Printer3 | Equipos finales | BOG / MAD | Ver 2.4 |

> Los puertos de los switches SW4 y SW5 y los PC/impresoras de BOG siguen el orden de la figura,
> y así se ajustaron con `show cdp neighbors` y *Always Show Port Labels*.

## 2.2 Direccionamiento IPv4 (núcleo ISP, `86.106.77.0/24`)

| Enlace | Subred | Lado A | Lado B |
|---|---|---|---|
| L1 | `86.106.77.0/30` | ISP_BOG Se0/2/0 `.1` | R1_BOG Se0/2/0 `.2` |
| L2 | `86.106.77.4/30` | ISP_BOG Se0/2/1 `.5` | ISP_NET Se0/2/0 `.6` |
| L3 | `86.106.77.8/30` | ISP_BOG Se0/3/0 `.9` | ISP_FL Se0/2/0 `.10` |
| L4 | `86.106.77.12/30` | ISP_NET Se0/2/1 `.13` | ISP_ESP Se0/2/1 `.14` |
| L5 | `86.106.77.16/30` | ISP_FL Se0/3/0 `.17` | ISP_ESP Se0/3/0 `.18` |
| L6 | `86.106.77.20/30` | ISP_NET Se0/3/0 `.21` | ISP_FL Se0/2/1 `.22` |
| L7 | `86.106.77.24/30` | ISP_ESP Se0/2/0 `.25` | R2_ESP Se0/2/0 `.26` |

El túnel se origina entre R1_BOG `86.106.77.2` y R2_ESP `86.106.77.26`.
Los puertos seriales reales son `Se0/2/x` y `Se0/3/x`, y los identifiqué con CDP.
En todos los enlaces el `clock rate` quedó configurado; en el extremo DTE el router responde
que el comando solo aplica a DCE, y lo ignoré.

## 2.3 Direccionamiento IPv6

| Red | Prefijo | Direcciones |
|---|---|---|
| BOG (intranet) | `2001:1200:EA11::/48` | VLAN 10 guest `EA11:10::/64`, VLAN 20 internal `EA11:20::/64`, VLAN 30 servidores/impresoras `EA11:30::/64`, VLAN 99 nativa |
| DMZ | `2001:1200:EC11:1::/64` | R1_BOG `::1`, Web `::10`, DNS `::20`, Tracker `::30` |
| Túnel | `2001:1200:EC11:100::/64` | R1_BOG `::1`, R2_ESP `::2` |
| Loopbacks | `2001:1200:ED11::1/128`, `2001:1200:ED11::2/128` | R1_BOG, R2_ESP |
| MAD (intranet) | `2001:1200:EB21::/48` | VLAN 110 guest `EB21:110::/64`, VLAN 120 internal `EB21:120::/64`, VLAN 130 servidores/impresoras `EB21:130::/64`, VLAN 199 nativa |
| Enlace R2_ESP–MLSW | `2001:1200:EB21:1::/64` | R2_ESP `::1`, MLSW `::2` |

### Direcciones de servidores e impresoras (estáticas)

| Equipo | IPv6 | Gateway |
|---|---|---|
| DHCP_Server | `2001:1200:EA11:30::10/64` | `2001:1200:EA11:30::1` |
| Printer0 / Printer1 | `2001:1200:EA11:30::20/64` / `::21/64` | `2001:1200:EA11:30::1` |
| Web_Server | `2001:1200:EC11:1::10/64` | `2001:1200:EC11:1::1` |
| DNS Server | `2001:1200:EC11:1::20/64` | `2001:1200:EC11:1::1` |
| Tracker Server | `2001:1200:EC11:1::30/64` | `2001:1200:EC11:1::1` |
| Printer2 / Printer3 | `2001:1200:EB21:130::20/64` / `::21/64` | `2001:1200:EB21:130::1` |

## 2.4 VLAN y puertos

| Switch | Puerto | VLAN | Dispositivo |
|---|---|---|---|
| SW1 | Fa0/1 | trunk (nativa 99) | R1_BOG |
| SW2 | Fa0/1 | 30 | DHCP_Server |
| SW2 | Fa0/2 | 10 | PC1 |
| SW2 | Fa0/3 | 20 | PC2 |
| SW3 | Fa0/1 / Fa0/2 | 20 | PC3 / PC4 |
| SW3 | Fa0/3 / Fa0/4 | 30 | Printer0 / Printer1 |
| SW4 | Fa0/1 | 130 | Printer2 |
| SW4 | Fa0/2 / Fa0/3 | 110 / 120 | PC5 / PC6 |
| SW5 | Fa0/1 | 120 | PC7 |
| SW5 | Fa0/2 | 110 | PC8 |
| SW5 | Fa0/3 | 130 | Printer3 |
| MLSW_MAD | Gi0/1 / Gi0/2 | trunk (nativa 199) | SW4 / SW5 |
| MLSW_MAD | Fa0/1 | routed | R2_ESP |

Verificación de VLAN por puerto: cada PC muestra el prefijo de su VLAN al usar SLAAC o
la dirección estática (`…EA11:10:…` guest, `…EA11:20:…` internal, etc.).

## 2.5 Protocolos de enrutamiento
- **EIGRP AS 1 (IPv4)** en el núcleo ISP, con `router-id` fijo en cada ISP.
- **OSPF 1, área 0 (IPv4)** en el triángulo inferior (L3 y L5).
- **Redistribución mutua** en ISP_BOG, ISP_FL e ISP_ESP. ISP_FL corre EIGRP en el enlace L6 y OSPF en L3 y L5.
- **EIGRP AS 101 (IPv6)** entre R1_BOG y R2_ESP, a través del túnel.
- **Rutas estáticas IPv6** en MAD, porque el MLSW de PT no soporta `ipv6 router eigrp`.