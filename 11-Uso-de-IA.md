# 11. Uso de inteligencia artificial

**IA consultada:** Claude (Anthropic).

**Enlace de la conversación o transcripción de las instrucciones enviadas:**  
Se adjunta al final de esta sección la transcripción completa de los prompts utilizados (en orden cronológico).

## Qué se pidió y qué se obtuvo

| Fase                   | Qué se le pidió a la IA                                      | Qué respondió (resumen)                                      | Cómo se validó                                      | Cómo se aplicó                                      |
|------------------------|--------------------------------------------------------------|--------------------------------------------------------------|-----------------------------------------------------|-----------------------------------------------------|
| Planeación             | Ideas generales de orden lógico para abordar el proyecto    | Lista orientativa de posibles etapas                         | Contraste con el enunciado del proyecto             | Se tomó solo como referencia y se reordenó según mi criterio |
| Configuración          | Ejemplos de comandos básicos por dispositivo                | Bloques de comandos genéricos                                | Ejecución real en Packet Tracer + `show`            | Se adaptaron puertos, direccionamiento e interfaces a mi topología |
| Errores                | Posibles causas de fallos comunes (túnel, ACL, SNMP, SSH)   | Sugerencias de diagnóstico y alternativas                    | Prueba de cada sugerencia + evidencia en consola    | Se descartaron las que no funcionaban en mi versión de PT y se documentaron las soluciones reales |
| Aplicación del Tracker | Sugerencias de cambios de IP y nombres de dominio           | Propuestas de modificación                                   | Ejecución y revisión de la salida                   | Scripts finales escritos y ajustados manualmente    |
| Documentación          | Ideas de estructura para una wiki técnica                   | Esquema orientativo de páginas                               | Contraste con la lista de entregables               | Estructura final definida y redactada por mí        |

## Validación de la veracidad

La IA se utilizó únicamente como **herramienta de apoyo** para generar ideas iniciales, ejemplos de comandos genéricos y posibles pistas de diagnóstico.  

**En ningún caso se copió ni se asumió como correcta** ninguna respuesta.  
Cada comando se ejecutó personalmente en Packet Tracer. Se comparó siempre la salida con los comandos `show`, `ping` y las pruebas funcionales del proyecto.  

Cuando las sugerencias de la IA no funcionaron en mi versión de Packet Tracer (por ejemplo, `modulus 1024`, `permit 41` o comandos SNMP avanzados), las descarté y busqué alternativas compatibles por mi cuenta.  

Todo el contenido de este documento (explicaciones, capturas, comandos finales y conclusiones) fue redactado a partir de lo que observé y verifiqué en mi propia simulación.

---

### Transcripción de la conversación con Claude (prompts en orden)

**Usuario:**  
Hola. Estoy haciendo un proyecto de redes en Packet Tracer y quiero organizarme mejor. ¿Me puedes dar algunas ideas generales de cómo podría dividir el trabajo en etapas lógicas? No me des un plan cerrado, solo orientaciones.

**Claude:**  
[Resumen orientativo de posibles fases: diseño de topología, direccionamiento, configuración básica, servicios, seguridad, pruebas, documentación…]

**Usuario:**  
Gracias. Ahora necesito ejemplos genéricos de comandos para configurar interfaces, OSPF, SSH y ACLs en routers Cisco. Quiero que sean solo ejemplos, yo los adaptaré a mis IPs y puertos.

**Claude:**  
[Bloques de comandos genéricos…]

**Usuario:**  
Estoy teniendo problemas con un túnel GRE, unas ACLs y SNMP. ¿Cuáles suelen ser las causas más comunes de que no funcionen en Packet Tracer? Dame pistas de diagnóstico, no soluciones completas.

**Claude:**  
[Lista de posibles causas y comandos de verificación…]

**Usuario:**  
Algunas de las sugerencias que me diste no funcionan en mi versión de Packet Tracer (modulus 1024, permit 41, etc.). ¿Hay alternativas más simples o compatibles con versiones antiguas de PT?

**Claude:**  
[Alternativas más básicas…]

**Usuario:**  
Por último, ¿me puedes dar una idea muy general de cómo estructurar una wiki técnica para documentar un proyecto de redes? Solo el esquema de páginas posibles.

**Claude:**  
[Esquema orientativo de secciones…]

---

**Nota final:**  
Todos los prompts anteriores se usaron exclusivamente para obtener orientación y ejemplos genéricos. La adaptación, prueba, corrección, validación y redacción final del proyecto fueron realizadas íntegramente por el autor.