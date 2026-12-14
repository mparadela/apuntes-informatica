# 1713 · Proyecto Intermodular (SMR)

## Fase 2 · 2. La visita técnica: qué hay ya

La propuesta · Apartado 2 de la propuesta técnica · RA2.a · RA2.c · 2º SMR

*En un proyecto de sistemas y redes no se puede proponer nada sin ver el sitio. ¿Dónde está el router? ¿Cuántos metros hay hasta la otra sala? ¿Qué tienen los ordenadores por dentro? Esta página explica cómo preparar y hacer una visita técnica y cómo dejar por escrito la situación de partida. Los ejemplos usan la biblioteca de Valdecierzo, el caso inventado de esta guía.*

## Qué vais a conseguir

**Resultado:** el apartado 2 de la propuesta técnica (situación de partida): inventario de equipos, esquema de lo que hay y medidas del sitio, con la hoja de la visita como anexo.

**Antes necesitáis:** el apartado 1 (necesidades) y permiso del cliente para la visita, con día y hora.

## 1. Qué se mira en una visita

| Bloque | Qué se anota |
|---|---|
| Equipos | Marca y modelo, procesador, memoria, disco (tipo y capacidad), sistema operativo, estado, número de inventario si lo hay |
| Red | Dónde está el router y de quién es, si hay switch, tomas de red y si funcionan, por dónde podrían ir cables |
| Wifi | Dónde llega bien, dónde mal y dónde nada (una prueba con el móvil en cada sala) |
| Electricidad | Enchufes cerca de donde irían los equipos, regletas encadenadas, si hay sitio para un SAI |
| Espacio | Plano a mano alzada con medidas aproximadas: distancias, alturas, puertas, muros gruesos |
| Periféricos | Impresoras, escáneres y cómo están conectados |

## 2. Cómo sacar los datos de un equipo

Sin abrir nada, desde el propio sistema:

- **Windows:** la ventana *Información del sistema* (`msinfo32`) muestra procesador, memoria y versión del sistema. El *Administrador de tareas*, en *Rendimiento*, dice si el disco es SSD o HDD.
- **Linux:**

```bash
lscpu
free -h
lsblk -o NAME,SIZE,ROTA,MODEL
```

En `lsblk`, la columna `ROTA` vale 1 si el disco es mecánico y 0 si es SSD.

Para la **salud del disco** se puede leer el estado SMART con una herramienta como `smartctl` (del paquete smartmontools) o con un programa que lo muestre. Un disco con sectores reasignados o pendientes es un candidato a cambiarse.

Mirad también **si el sistema operativo sigue recibiendo actualizaciones de seguridad**. Por ejemplo, Windows 10 dejó de tener soporte general en octubre de 2025: comprobad en la web de Microsoft en qué situación está cada versión antes de escribirlo.

## 3. Reglas de la visita

- **No se toca nada sin permiso.** Mirar no es configurar. Si hay que encender algo, lo pide la persona que pregunta y lo autoriza el cliente.
- **Datos personales:** ni se abren documentos ni se hacen fotos de pantallas con datos. Si hay que entrar en el ordenador de gestión, lo hace el cliente delante.
- **Fotos con permiso,** de etiquetas, conexiones y sitios por donde irían cables.
- **Lo que no se puede comprobar, se marca.** «La toma de la sala infantil no sabemos si funciona: no teníamos comprobador».

## Paso a paso

1. **Preparad la hoja de visita** (la plantilla de abajo) y repartid bloques: quién mira equipos, quién red y wifi, quién mide.
2. **Llevad lo necesario:** metro, móvil para probar la wifi, libreta, y si se puede, comprobador de cable.
3. **Haced la visita** con el cliente presente. Al llegar, recordad qué vais a mirar y que no vais a tocar nada.
4. **Rellenad la hoja allí mismo.** Lo que se apunta «luego» se olvida.
5. **Pasad a limpio** el inventario y dibujad el esquema de lo que hay.
6. **Escribid las conclusiones:** qué se puede aprovechar, qué no y qué falta por saber.
7. **Revisad el apartado 1:** si la visita cambia alguna necesidad, se cambia.

## Errores comunes

- **Ir sin hoja** y volver sin la mitad de los datos.
- **Inventarios incompletos:** «PC normal, va lento».
- **No medir distancias.** Luego no se sabe cuánto cable comprar ni si la wifi llegará.
- **Proponer ya la solución** durante la visita. Primero se mira, después se decide.

## Resuelto con la biblioteca de Valdecierzo

### 2.1 Inventario (extracto)

| Id | Equipo | CPU | RAM | Disco | Sistema | Estado y observaciones |
|---|---|---|---|---|---|---|
| P1-P4 | Sobremesa iguales, uso público | Procesador de doble núcleo de hace unos diez años | 4 GB | HDD 500 GB | Windows 10 | Tardan unos 4 min en arrancar; disco de P3 con sectores reasignados (SMART) |
| G1 | Sobremesa, gestión | Procesador de cuatro núcleos, unos seis años | 8 GB | SSD 240 GB | Windows 10 | Va bien; tiene la impresora por USB |
| IMP | Multifunción láser | — | — | — | — | Tiene puerto de red sin usar |
| R1 | Router de la operadora | — | — | — | — | En el mostrador; la clave de la wifi está pegada en la pared; Elena no tiene la contraseña de administración |

### 2.2 Esquema de lo que hay

```plaintext
Internet ── R1 (router operadora, wifi única) ──┬── G1 (gestión) ── IMP (USB)
                                                ├── P1 … P4 (por cable, latiguillos sueltos)
                                                └── wifi: público y portátil de Elena, todos juntos
```

### 2.3 Medidas y sitio

| Dato | Valor | Cómo se ha obtenido |
|---|---|---|
| Distancia del router a la escalera | Unos 12 m | Metro |
| Distancia de la escalera a la sala infantil | Unos 8 m más una planta | Metro |
| Wifi en la sala infantil | Una raya; las páginas no cargan | Prueba con el móvil |
| Muros | Piedra, unos 60 cm | Observación |
| Enchufes arriba | Dos, en la pared del fondo | Observación |
| Toma de red arriba | Hay una, sin saber si llega a algún sitio | No comprobada: sin comprobador |

### 2.4 Conclusiones de la visita

- P1-P4 se pueden aprovechar si se cambian los discos por SSD y se amplía la memoria (a comprobar en la Fase 2 · 4).
- G1 está bien, pero comparte red y wifi con el público: confirma la necesidad N3.
- La impresora tiene red: se podría compartir sin pasar por G1.
- Pendiente: comprobar la toma de red de arriba y si el router de la operadora permite una red de invitados.

## Plantilla para vuestro trabajo

**2.1 Inventario**

| Id | Equipo | CPU | RAM | Disco (tipo y capacidad) | Sistema y si tiene soporte | Estado y observaciones |
|---|---|---|---|---|---|---|
| | | | | | | |

**2.2 Esquema de lo que hay** (dibujo o texto)

**2.3 Medidas y sitio**

| Dato | Valor | Cómo se ha obtenido (medido, observado, no comprobado) |
|---|---|---|
| | | |

**2.4 Conclusiones de la visita:** qué se aprovecha, qué no, qué falta por saber.

## Antes de darlo por terminado

- [ ] Cada equipo tiene CPU, RAM, disco, sistema y estado.
- [ ] Hay un esquema de la red tal como está hoy.
- [ ] Están medidas las distancias que necesitaréis para cable y wifi.
- [ ] Lo que no se ha podido comprobar está marcado.
- [ ] No hay en el documento datos personales ni fotos de pantallas con datos.
- [ ] Habéis revisado el apartado 1 con lo que ha salido de la visita.
