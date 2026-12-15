# 1713 · Proyecto Intermodular (SMR)

## Fase 5 · 2. El vocabulario técnico en inglés

La comunicación · RA5.d · 2º SMR

*En sistemas y redes, muchos términos se usan en inglés aunque se hable en castellano: en los menús de un router, en las fichas técnicas, en los mensajes de error y en las ofertas de empleo. Esta página reúne los que aparecen en un proyecto como el vuestro y explica cómo aprovecharlos. Los ejemplos usan la biblioteca de Valdecierzo, el caso inventado de esta guía.*

## Qué vais a conseguir

**Resultado:** el glosario de vuestro proyecto: los términos en inglés que habéis usado, qué significan y dónde aparecen; y saber leer la ficha técnica en inglés de un componente.

**Antes necesitáis:** nada. El glosario se va completando durante todo el proyecto.

## 1. Por qué importa

- **Las fichas técnicas** (*datasheets*) de los fabricantes suelen estar en inglés, y es donde están los datos fiables.
- **Los menús y mensajes** de equipos y programas a menudo no están traducidos, o la traducción confunde.
- **Buscar una solución** a un error funciona mucho mejor con el mensaje exacto en inglés.
- **En la defensa** se espera que uséis los términos con precisión.

Conocer un término es saber qué significa, **reconocerlo** donde aparece y **usarlo** bien. No hace falta traducirlo todo: si en el sector se dice «switch», se dice «switch».

## 2. Términos frecuentes en un proyecto de SMR

### Equipos y componentes

| Término | Qué es | Dónde lo veréis |
|---|---|---|
| SSD (*solid-state drive*) / HDD (*hard disk drive*) | Disco de estado sólido / disco mecánico | Fichas, tiendas, BIOS |
| RAM | Memoria de trabajo del equipo | Fichas, BIOS |
| BIOS / UEFI | Firmware que arranca el equipo y permite configurarlo | Al encender |
| SMART | Datos de salud que guarda el propio disco | Herramientas de diagnóstico |
| *Firmware* | Software interno de un dispositivo | Actualizaciones de routers y puntos de acceso |
| UPS | Sistema de alimentación ininterrumpida (en castellano, SAI) | Catálogos |
| *End of life* (EOL) / *end of support* | Fin de fabricación / fin de las actualizaciones | Webs de fabricantes |

### Redes

| Término | Qué es | Dónde lo veréis |
|---|---|---|
| LAN / WLAN | Red local cableada / inalámbrica | Menús del router |
| VLAN | Red local virtual: separa redes sobre el mismo equipo físico | Routers y switches gestionables |
| *Access point* (AP) | Punto de acceso wifi | Catálogos, esquemas |
| *Guest network* | Red de invitados, aislada de la principal | Menús del router |
| DHCP | Servicio que reparte direcciones IP automáticamente | Menús del router |
| DNS | Servicio que traduce nombres a direcciones IP | Configuración de red |
| *Default gateway* | Puerta de enlace: por dónde sale el tráfico hacia otras redes | Configuración de red |
| *Subnet mask* | Máscara de subred | Configuración de red |
| *Patch cord* / *patch panel* | Latiguillo / panel de parcheo | Armarios de red |
| PoE (*Power over Ethernet*) | Alimentación eléctrica por el cable de red | Fichas de puntos de acceso y switches |
| *Packet loss* / *latency* / *bandwidth* / *throughput* | Pérdida de paquetes / retardo / ancho de banda / caudal real | Pruebas de red |
| *Cable tester* / *crimping tool* | Comprobador de cable / crimpadora | Taller |

### Proyecto y trabajo

| Término | Qué es | Dónde lo veréis |
|---|---|---|
| *Scope* | Alcance: lo que entra y lo que no | Propuestas, contratos |
| *Stakeholder* | Cualquier persona u organización afectada por el proyecto | Gestión de proyectos |
| *Milestone* / *deadline* | Hito / fecha límite | Calendarios |
| *Gantt chart* | Diagrama de Gantt | Planificación |
| *Backup* | Copia de seguridad | En todas partes |
| *Rollback* | Volver a la situación anterior si un cambio sale mal | Planes de imprevistos |
| *Troubleshooting* | Diagnóstico y resolución de problemas | Manuales, soporte |
| *Ticket* | Registro de una incidencia en un sistema de soporte | Empresas de mantenimiento |
| SLA (*service level agreement*) | Acuerdo de nivel de servicio: tiempos de respuesta comprometidos | Contratos de mantenimiento |
| *Acceptance test* | Prueba de aceptación | Cierre del proyecto |

## 3. Leer una ficha técnica

Una ficha técnica tiene casi siempre las mismas secciones. Buscad estas palabras:

| Sección | Qué buscar en ella |
|---|---|
| *Specifications* | Los datos técnicos |
| *Interface* | Cómo se conecta (por ejemplo, SATA o NVMe en un disco) |
| *Form factor* | Tamaño y formato físico |
| *Power consumption* | Consumo |
| *Operating temperature* | Temperatura a la que funciona |
| *Compatibility* / *requirements* | Con qué funciona y qué necesita |
| *Warranty* | Garantía |

## Paso a paso

1. **Abrid un documento de glosario** en la carpeta del equipo desde la Fase 1.
2. **Cada vez que aparezca un término en inglés** en un menú, una ficha o un error, apuntadlo con su significado y dónde lo visteis.
3. **Al elegir un componente,** leed su ficha técnica en inglés y sacad los datos de la tabla del apartado 3.
4. **Al buscar un error,** copiad el mensaje exacto en inglés.
5. **Antes de la defensa,** repasad el glosario y practicad explicando en voz alta los diez términos más importantes de vuestro proyecto.

## Errores comunes

- **Usar el término sin saber qué es.** En la defensa os pueden preguntar.
- **Traducciones literales** que nadie usa en el sector.
- **Confundir términos parecidos:** *bandwidth* (lo que admite el enlace) no es *throughput* (lo que pasa de verdad).

## Resuelto con la biblioteca de Valdecierzo

### Glosario del proyecto (extracto)

| Término | Qué significa en nuestro proyecto | Dónde apareció |
|---|---|---|
| *Guest network* | La opción del router para la red del público | Menú del router (viabilidad V5) |
| PoE | El punto de acceso de arriba se alimenta por el cable de red | Ficha técnica del punto de acceso |
| *Reallocated sectors* | Sectores reasignados: el disco de P3 empezaba a fallar | Datos SMART en la visita |
| *Packet loss* | El 25 % de pérdida en la sala infantil antes del punto de acceso | Prueba V4 |
| *Rollback* | Si el router nuevo fallaba, volver a conectar el de la operadora tal cual | Plan de imprevistos |

### Ficha técnica del SSD (datos que se sacaron)

| En la ficha | Valor | Lo que nos dice |
|---|---|---|
| *Interface* | SATA III | Encaja con la placa de los P1-P4 |
| *Form factor* | 2,5" | Cabe en el soporte del disco viejo |
| *Warranty* | 3 years | Se anota en la documentación para el cliente |

## Plantilla para vuestro trabajo

**Glosario del proyecto**

| Término | Qué significa en nuestro proyecto | Dónde apareció |
|---|---|---|
| | | |

## Antes de darlo por terminado

- [ ] El glosario tiene los términos que de verdad han aparecido en vuestro proyecto.
- [ ] Cada término dice dónde apareció.
- [ ] Habéis sacado datos de al menos una ficha técnica en inglés.
- [ ] Cada persona puede explicar los diez términos clave sin mirar.
