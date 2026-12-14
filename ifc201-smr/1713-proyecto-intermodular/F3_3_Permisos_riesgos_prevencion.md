# 1713 · Proyecto Intermodular (SMR)

## Fase 3 · 3. Permisos, riesgos y prevención

La planificación · Apartado 3 del plan de ejecución · RA3.c · RA3.d · RA3.e · 2º SMR

*Trabajar en casa de otro tiene condiciones: hay que tener permiso para entrar, para tocar, para pasar un cable o para acceder a unos datos. Y montar equipos y redes tiene riesgos para quien lo hace: electricidad, escaleras, cargas, muchas horas de pantalla. Esta página explica cómo identificar los permisos que hacen falta y cómo planificar la prevención de riesgos. Los ejemplos usan la biblioteca de Valdecierzo, el caso inventado de esta guía.*

## Qué vais a conseguir

**Resultado:** el apartado 3 del plan de ejecución: los permisos y autorizaciones que hacen falta, las actividades con riesgo y las medidas y equipos de prevención de cada una.

**Antes necesitáis:** los apartados 1 y 2 (actividades, recursos y logística).

## 1. Permisos y autorizaciones (RA3.c)

La pregunta es: **¿quién tiene que decir que sí** antes de que hagamos esto? Algunos casos típicos en un proyecto de sistemas y redes:

| Situación | Qué permiso | De quién |
|---|---|---|
| Entrar en el sitio fuera de horario | Autorización, llaves, código de alarma | Del responsable del edificio |
| Hacer obras pequeñas (taladrar, canaletas, pasar cables por paredes) | Autorización; en algunos edificios, licencia o permiso especial | Del propietario; si es un edificio público o protegido, consultad al organismo responsable |
| Tocar equipos que no son vuestros | Autorización por escrito de qué se puede tocar | Del cliente |
| Acceder a equipos con datos personales | Un contrato que diga qué se puede hacer con esos datos (encargo del tratamiento) | Del responsable de esos datos |
| Instalar software | Licencia que lo permita | Del fabricante: leed las condiciones |
| Retirar y tirar equipos o discos | Autorización para retirar y gestión correcta como residuo | Del propietario |

Sobre los datos: si la empresa accede a datos personales por cuenta del cliente, el cliente es el **responsable** del tratamiento y la empresa es la **encargada**, y debe haber un contrato entre ambos (RGPD y Ley Orgánica 3/2018). La Agencia Española de Protección de Datos tiene guías para aplicarlo.

Sobre los residuos: los aparatos eléctricos y electrónicos, y sus discos, tienen su propia normativa de residuos (en España, el Real Decreto 110/2015, sobre RAEE). Antes de tirar un disco, se borra de forma segura o se destruye.

## 2. Actividades con riesgo (RA3.d)

Recorred la lista de actividades y preguntad, en cada una: **¿qué le puede pasar a quien la hace?** Los riesgos habituales en el trabajo de SMR:

| Riesgo | Cuándo aparece |
|---|---|
| Eléctrico | Abrir equipos enchufados, fuentes de alimentación, manipular regletas o tomas |
| Caídas | Subir a escaleras o sillas para pasar cables o poner un punto de acceso |
| Cortes y golpes | Chapas de cajas, herramientas, crimpadora |
| Cargas | Mover equipos, monitores, cajas de material |
| Pantallas | Muchas horas configurando delante de una pantalla |
| Polvo | Equipos viejos que llevan años sin abrirse |
| Electricidad estática | No daña a la persona, pero sí a los componentes |

## 3. El plan de prevención y los medios (RA3.e)

Para cada actividad con riesgo: **qué medida** se toma, **con qué medio o equipo** y **quién lo comprueba**. La norma general es la **Ley 31/1995 de Prevención de Riesgos Laborales**. Para riesgos concretos hay normas específicas, por ejemplo el Real Decreto 614/2001 (riesgo eléctrico), el Real Decreto 487/1997 (manipulación manual de cargas) y el Real Decreto 488/1997 (pantallas de visualización). El INSST publica guías técnicas para aplicarlas. Comprobad en el BOE la versión vigente de cada una.

Un orden útil para elegir medidas: primero **evitar** el riesgo (desenchufar antes de abrir), después **protegerse** (pulsera antiestática, guantes) y, por último, **avisar** (señalizar la zona de trabajo).

Si el sitio es de otro, preguntad también por **sus** riesgos y normas: dónde está el cuadro eléctrico, si hay zonas a las que no se puede pasar, qué hacer en caso de emergencia.

## Paso a paso

1. **Recorred las actividades** y preguntad en cada una: ¿quién tiene que dar permiso?
2. **Para cada permiso:** qué se pide, a quién, quién lo pide y para cuándo. Pasadlo a la logística.
3. **Recorred otra vez las actividades** preguntando: ¿qué le puede pasar a quien la hace?
4. **Para cada riesgo:** medida, medio o equipo, y quién lo comprueba.
5. **Añadid al material** los equipos de prevención que falten (escalera adecuada, pulsera, guantes).
6. **Preguntad al cliente** por los riesgos y normas de su edificio.

## Errores comunes

- **Dar por hecho que el cliente puede autorizarlo todo.** A veces el edificio es de otro.
- **Olvidar los datos personales** al tocar el ordenador de gestión.
- **Medidas genéricas** («tener cuidado»).
- **Prevención sin medios:** decir «usar escalera» y no llevarla.
- **Tirar discos sin borrarlos.**

## Resuelto con la biblioteca de Valdecierzo

### 3.1 Permisos y autorizaciones

| Actividad | Permiso | De quién | Quién lo pide y para cuándo | Estado |
|---|---|---|---|---|
| A5-A9 | Entrar por la mañana: llaves y alarma | Ayuntamiento | Persona C, en la semana 1 | Pedido |
| A8 | Pasar un cable de 3 m con canaleta junto a la escalera | Ayuntamiento (el edificio es municipal y antiguo; a confirmar si está protegido) | Persona C, en la semana 1 | Pendiente |
| A7 | Acceso a la administración del router | Ayuntamiento u operadora | Persona C, en la semana 1 | Pendiente |
| A7, A9 | Tocar G1 y la red de gestión: contrato de encargo del tratamiento, porque G1 tiene datos de socios | Ayuntamiento (responsable de los datos) | Gerencia de la empresa, antes de empezar | Pendiente |
| A6 | Licencias del sistema y de la ofimática de los puestos públicos | — | Comprobado: software libre, sus licencias permiten este uso | Hecho |
| A5 | Retirar los 4 discos viejos y llevarlos al punto limpio, borrados | Ayuntamiento | Persona A, en A5 | Pendiente |

### 3.2 Riesgos y prevención

| Actividad | Riesgo | Medida | Medio o equipo | Quién lo comprueba |
|---|---|---|---|---|
| A5 | Eléctrico | Desenchufar y pulsar el botón de encendido antes de abrir | — | Quien revisa A5 |
| A5 | Cortes y polvo | Guantes finos; limpiar con aire fuera de la sala | Guantes, bote de aire | Responsable de A5 |
| A5 | Estática (componentes) | Pulsera conectada al chasis | Pulsera antiestática | Responsable de A5 |
| A8 | Caída | Escalera de tijera estable, nunca silla; otra persona sujeta | Escalera de la empresa | Quien revisa A8 |
| A5, A6 | Cargas | Mover los equipos de uno en uno, sin girar la espalda | Carro si hay | Todos |
| A6, A7 | Pantallas | Pausas; silla y pantalla a la altura adecuada si se va a estar mucho rato | — | Cada persona |
| Todas | Emergencia | Saber dónde está el cuadro eléctrico y la salida | Preguntado a Elena | Responsable de A10 |

## Plantilla para vuestro trabajo

**3.1 Permisos y autorizaciones**

| Actividad | Permiso | De quién | Quién lo pide y para cuándo | Estado |
|---|---|---|---|---|
| | | | | |

**3.2 Riesgos y prevención**

| Actividad | Riesgo | Medida | Medio o equipo | Quién lo comprueba |
|---|---|---|---|---|
| | | | | |

## Antes de darlo por terminado

- [ ] Habéis recorrido todas las actividades buscando permisos.
- [ ] Cada permiso tiene a quién se pide, quién lo pide y para cuándo, y está en la logística.
- [ ] Si se tocan datos personales, está el permiso correspondiente.
- [ ] Habéis recorrido todas las actividades buscando riesgos.
- [ ] Cada riesgo tiene una medida concreta y el medio para aplicarla.
- [ ] Los equipos de prevención están en la lista de material.
- [ ] Las normas citadas están comprobadas en el BOE.
