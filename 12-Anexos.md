# 12. Anexos

## Configuraciones exportadas
Un archivo `.txt` por equipo, con `show running-config`, en `/configs/`:
R1_BOG, R2_ESP, ISP_BOG, ISP_NET, ISP_FL, ISP_ESP, MLSW_MAD, SW1_Intranet, SW2_Intranet, SW3_Intranet, SW4_Intranet, SW5_Intranet, SW_DMZ.

Los servidores (DHCP_Server, Web_Server, DNS Server, Tracker Server) se exportan con sus
scripts de la pestaña Programming en `/scripts/`.

Archivo de simulación: `red_vFINAL.pkt` en `/packet-tracer/`.

Estructura del repositorio:

```text
/configs/        R1_BOG.txt  R2_ESP.txt  ISP_*.txt  MLSW_MAD.txt  SW*.txt
/scripts/        tracker_relay.py  tracker_pc4.py  tracker_pc7.py
/packet-tracer/  red_vFINAL.pkt
/img/            capturas usadas en la Wiki
README.md
```
