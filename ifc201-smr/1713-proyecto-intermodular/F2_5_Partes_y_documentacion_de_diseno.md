# 1713 · Proyecto Intermodular (SMR)

## Fase 2 · 5. Las partes del proyecto y la documentación de diseño

La propuesta · Apartados 5 y 6 de la propuesta técnica · RA2.f · RA2.i · 2º SMR

*Con la solución elegida y comprobada, toca dividirla en partes y dibujarla para que cualquiera la entienda y la pueda montar: el esquema de red, el plano, las direcciones, la lista de equipos y su configuración. Es la documentación que usará quien instale y quien mantenga. Los ejemplos usan la biblioteca de Valdecierzo, el caso inventado de esta guía.*

## Qué vais a conseguir

**Resultado:** el apartado 5 (partes del proyecto) y el apartado 6 (documentación de diseño) de la propuesta técnica.

**Antes necesitáis:** los apartados 3 (solución elegida) y 4 (viabilidad).

## 1. Las partes del proyecto (RA2.f)

Una **parte** es un bloque del proyecto que se puede entender, montar y probar por separado. Dividir bien sirve para tres cosas: no olvidar nada, poder repartir el trabajo y poder presupuestar cada bloque.

En un proyecto de sistemas y redes las partes suelen ser de estos tipos:

| Tipo de parte | Ejemplos |
|---|---|
| Equipos | Ampliar, reparar, instalar sistema, configurar |
| Red física | Cableado, tomas, armario o caja, puntos de acceso |
| Red lógica | Direccionamiento, redes separadas, wifi |
| Servicios | Impresión, copias de seguridad, carpetas compartidas |
| Seguridad | Usuarios y contraseñas, actualizaciones, separación de redes |
| Entrega | Pruebas, documentación, formación del cliente |

De cada parte: qué incluye, qué necesidad cubre y de qué otra parte depende. Si una necesidad no está en ninguna parte, nadie la va a hacer.

## 2. La documentación de diseño (RA2.i)

**Definir** la documentación es decidir qué documentos hacen falta; **elaborarla** es hacerlos. En un proyecto como los vuestros, como mínimo:

| Documento | Qué muestra | Para quién |
|---|---|---|
| Esquema lógico de red | Qué equipos hay, cómo se conectan y en qué red está cada uno | Quien configura y quien mantiene |
| Plano físico | Dónde está cada equipo y por dónde va cada cable, sobre el plano del sitio | Quien instala |
| Tabla de direccionamiento | Redes, rangos, direcciones fijas, puerta de enlace | Quien configura |
| Tabla de equipos | Cada equipo con su nombre, hardware final, sistema y función | Quien mantiene |
| Configuración de servicios | Qué servicio, en qué equipo, para quién, con qué ajustes importantes | Quien configura y quien mantiene |

Reglas de una buena documentación:

- **Nombres coherentes** en todos los documentos: si en el esquema es «AP-ARRIBA», en la tabla también.
- **Símbolos y leyenda** en los dibujos. Una herramienta de diagramas (por ejemplo, diagrams.net) ayuda, pero un dibujo a mano claro también vale.
- **Ninguna contraseña real** en la documentación. Se dice dónde se guardan, no cuáles son.
- **Versión y fecha** en cada documento: van a cambiar.

## Paso a paso

1. **Haced la lista de partes** a partir de las soluciones elegidas. Comprobad que cada necesidad está en alguna.
2. **Ordenadlas por dependencias:** ¿qué tiene que estar antes?
3. **Dibujad el esquema lógico** de cómo quedará la red.
4. **Dibujad el plano físico** sobre el plano de la visita.
5. **Haced la tabla de direccionamiento:** una red por cada grupo que haya que separar, rangos y direcciones fijas.
6. **Haced la tabla de equipos** con el hardware final, no el de ahora.
7. **Describid la configuración** de cada servicio.
8. **Revisad la coherencia:** mismos nombres y mismas direcciones en todos los documentos.

## Errores comunes

- **Partes que son tareas sueltas** («comprar cable»). Una parte es un bloque con resultado.
- **Un esquema sin leyenda** o con nombres que no coinciden con las tablas.
- **Dibujar la red de ahora** en vez de la que va a quedar.
- **Direcciones que se pisan** entre redes, o el mismo rango para la red pública y la de gestión.
- **Contraseñas en el documento.**

## Resuelto con la biblioteca de Valdecierzo

### 5 · Partes del proyecto

| Parte | Qué incluye | Necesidad | Depende de |
|---|---|---|---|
| PA1 · Puestos públicos | SSD y memoria en P1-P4, instalación del sistema, escritorio sencillo, restauración al reiniciar | N1 | — |
| PA2 · Red y wifi | Separar red pública y de gestión, punto de acceso arriba, cable de la toma de arriba | N2, N3 | Acceso al router o router propio (viabilidad) |
| PA3 · Impresión | Impresora en red accesible desde los puestos públicos y desde gestión | N4 | PA2 |
| PA4 · Entrega | Pruebas, documentación, hoja de ayuda para el público, explicación a Elena | Todas | PA1-PA3 |

### 6.1 Esquema lógico

```plaintext
Internet
   │
 R1 router (operadora o propio)
   ├── Red GESTIÓN 192.168.10.0/24 ── G1 (gestión)
   │
   └── Red PÚBLICA 192.168.20.0/24
          ├── P1 … P4 (por cable)
          ├── IMP (impresora, dirección fija)
          ├── AP-ARRIBA (punto de acceso, sala infantil)
          └── wifi BIBLIO-PUBLICO (portátiles y móviles)
```

La impresora va en la red pública porque la usa sobre todo el público. Elena imprime en ella desde G1 a través de una regla que solo permite el paso de G1 a la impresora (a confirmar si el router lo permite; si no, ver viabilidad).

### 6.2 Tabla de direccionamiento

| Red | Rango | Puerta de enlace | Direcciones fijas | Direcciones automáticas (DHCP) |
|---|---|---|---|---|
| Gestión | 192.168.10.0/24 | .1 | G1 = .10 | .100 a .120 |
| Pública | 192.168.20.0/24 | .1 | IMP = .5 · AP-ARRIBA = .6 | .100 a .200 |

### 6.3 Tabla de equipos (extracto)

| Nombre | Hardware final | Sistema | Red | Función |
|---|---|---|---|---|
| PUB-01 … PUB-04 | Los de siempre, con SSD 240 GB y 8 GB de RAM | Linux, con restauración al reiniciar | Pública | Puestos del público |
| G1 | Sin cambios | El que tiene (fuera del alcance) | Gestión | Préstamos y socios |
| AP-ARRIBA | Punto de acceso con alimentación por el propio cable de red (PoE) o con su adaptador | — | Pública | Wifi de la sala infantil |

### 6.4 Configuración de servicios (extracto)

| Servicio | Dónde | Para quién | Ajustes importantes |
|---|---|---|---|
| Wifi pública | R1 y AP-ARRIBA, mismo nombre de red | Público | Contraseña que se cambia cada trimestre y se da en el mostrador; aislamiento entre clientes si el equipo lo permite |
| Impresión | IMP | Público y G1 | Desde los puestos públicos, solo blanco y negro |

## Plantilla para vuestro trabajo

**5 · Partes del proyecto**

| Parte | Qué incluye | Necesidad que cubre | Depende de |
|---|---|---|---|
| PA1 · | | | |

**6.1 Esquema lógico** (dibujo con leyenda)

**6.2 Plano físico** (sobre el plano de la visita)

**6.3 Tabla de direccionamiento**

| Red | Rango | Puerta de enlace | Direcciones fijas | DHCP |
|---|---|---|---|---|
| | | | | |

**6.4 Tabla de equipos**

| Nombre | Hardware final | Sistema | Red | Función |
|---|---|---|---|---|
| | | | | |

**6.5 Configuración de servicios**

| Servicio | Dónde | Para quién | Ajustes importantes |
|---|---|---|---|
| | | | |

## Antes de darlo por terminado

- [ ] Cada necesidad del apartado 1 está en alguna parte.
- [ ] Cada parte dice de qué depende.
- [ ] Hay esquema lógico y plano físico, con leyenda, de cómo quedará.
- [ ] Las redes no se pisan y cada dirección fija está en la tabla.
- [ ] Los nombres de equipos coinciden en todos los documentos.
- [ ] No hay ninguna contraseña real escrita.
- [ ] Cada documento lleva versión y fecha.
