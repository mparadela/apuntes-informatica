# UD3 — Servidores de aplicaciones · Apuntes

**0614 · Despliegue de Aplicaciones Web · 2º DAW · IES Río Arba · Curso 2026-27**

**RA3 — Implanta aplicaciones web en servidores de aplicaciones, evaluando y aplicando criterios de configuración para su funcionamiento seguro.**

## Cómo usar estos apuntes

Estos apuntes están escritos para poder aprender la unidad **sin haber asistido a las clases**. Todo lo que hace falta para seguir cada apartado está dentro del texto: las explicaciones, los comandos con su salida esperada y los ejemplos completos. Si tienes un servidor Ubuntu con Apache, puedes reproducir cada ejemplo y comparar lo que ves con lo que aquí se muestra.

Cada apartado sigue el mismo orden: qué es la cosa y para qué sirve, cómo funciona, un ejemplo resuelto, un caso práctico sobre Solvia, la alternativa que se descarta y por qué, el error más frecuente, una nota técnica y, al final, unas preguntas para que compruebes que lo has entendido.

Las salidas que aparecen se han obtenido sobre **Ubuntu Server 24.04 con Tomcat 10.1.61 (paquete `tomcat10` de Ubuntu) y OpenJDK 21.0.13**. Si tu máquina tiene otra versión de Tomcat 10.1, cambiarán los números de versión que ves en las salidas. Los comandos son los mismos.

## Qué necesitas saber antes de empezar

Esta unidad parte de lo que se trabajó en las dos unidades anteriores. Si algo de esta lista no lo tienes claro, repásalo antes de seguir.

**Línea de comandos de Linux.** Se usan `cat` (mostrar un fichero), `grep` (buscar texto dentro de ficheros), `ls` (listar), `nano` (editor de texto en la terminal), `sudo` (ejecutar un comando con permisos de administrador) y `systemctl` (arrancar, parar y consultar servicios). Cada vez que aparece un comando con opciones, estos apuntes explican qué hace cada una.

**HTTP.** Una conversación web consiste en una **petición** del cliente (un método como `GET`, una dirección y unas cabeceras) y una **respuesta** del servidor (un código de estado como `200`, `404` o `500`, unas cabeceras y, normalmente, un cuerpo con la página). Con `curl -I` se piden solo las cabeceras de la respuesta, sin el cuerpo.

**Puertos.** Un puerto es un número que identifica a qué programa de una máquina va dirigida una conexión. Dos programas no pueden escuchar a la vez en el mismo puerto de la misma dirección. Apache escucha en el 80 (HTTP) y el 443 (HTTPS); MariaDB, en el 3306.

**Apache como servidor web.** En la unidad anterior se configuró Apache con sitios virtuales, módulos, HTTPS y control de acceso. En esta unidad Apache no desaparece: sigue siendo la puerta de entrada de todo lo que llega del navegador.

**Solvia, el proyecto del módulo.** Solvia es una aplicación web interna de gestión de incidencias (tickets de soporte informático), escrita en PHP con base de datos MariaDB. En la máquina del alumnado está instalada en `/var/www/solvia/`, se sirve por HTTPS con el nombre `solvia.test` y la carpeta pública es `/var/www/solvia/public`. Al terminar la unidad anterior, la máquina tiene este aspecto:

```plaintext
Navegador ──HTTPS 443──▶ Apache ──▶ PHP (Solvia) ──▶ MariaDB (3306)
```

En esta unidad se le añade una pieza nueva escrita en Java, la aplicación **estadisticas**, que muestra cifras de los tickets de Solvia. Esa pieza no la puede ejecutar Apache: necesita un servidor de aplicaciones. Al final de la unidad la máquina queda así:

```plaintext
Navegador ──HTTPS 443──▶ Apache ─┬─▶ PHP (Solvia) ───────────────┐
                                  │                               ├──▶ MariaDB (3306)
                                  └─▶ Tomcat (8080, solo local) ──┘
                                       aplicación «estadisticas»
```

**Java.** No hace falta saber programar en Java para seguir la unidad. Cuando aparezca código Java se explicará línea a línea. Basta con saber que un programa Java se compila a un formato intermedio (*bytecode*, ficheros `.class`) que no ejecuta el sistema operativo directamente, sino un programa llamado **máquina virtual de Java** (JVM).

## Convenciones

- Los comandos que tienes que escribir van en un recuadro marcado como «comando». Justo debajo, en otro marcado como «salida», está lo que debe aparecer en pantalla.
- Los ficheros de configuración o de código que tienes que escribir o editar van en recuadros con su propio lenguaje (por ejemplo, XML, Apache o Java).
- Los comandos que cambian algo en el sistema llevan `sudo` delante. Sin él, Linux responde con un error de permisos.
- Las salidas con fechas, números de proceso, tiempos o tamaños son de un servidor de pruebas: en el tuyo cambiarán. Lo importante es la forma.

## Índice

1. Qué es un servidor de aplicaciones; Tomcat, instalación y primer arranque *(CE 3.a)*
2. Estructura de configuración: directorios, `server.xml`, `web.xml`, `context.xml` y bibliotecas compartidas *(CE 3.b)*
3. Despliegue de aplicaciones: qué es un WAR, despliegue a mano y con el gestor *(CE 3.f)*
4. Cooperación Apache–Tomcat: proxy inverso sobre HTTPS *(CE 3.c)*
5. Seguridad de Tomcat: usuarios y roles, gestor restringido, versión oculta *(CE 3.d)*
6. Componentes web: servlet y JSP; la aplicación «estadisticas» de Solvia *(CE 3.e)*
7. Pruebas de funcionamiento y rendimiento; ajustes de memoria e hilos *(CE 3.g, 3.f)*
8. Documentación de la administración y recomendaciones de uso *(CE 3.h)*

Glosario · Referencias

*La CE 3.i (virtualización en la nube y en contenedores) se desarrolla en la unidad de Docker.*

---

## 1. Qué es un servidor de aplicaciones; Tomcat, instalación y primer arranque

Este apartado explica qué problema resuelve un servidor de aplicaciones, de qué piezas está hecho Tomcat y qué servicios ofrece a las aplicaciones que aloja. Termina con Tomcat instalado y respondiendo en tu máquina.

### 1.1 Qué es un servidor de aplicaciones

Un **servidor de aplicaciones** es un programa que **mantiene en ejecución el código de las aplicaciones web** y le ofrece los servicios que ese código necesita para atender peticiones: recibir las conexiones, repartir el trabajo entre hilos, guardar las sesiones de los usuarios, conectarse a bases de datos, controlar quién puede entrar y registrar lo que ocurre.

Para ver por qué hace falta, compara cómo se atiende una petición de Solvia hoy con cómo se atendería una de la aplicación Java.

Cuando el navegador pide `https://solvia.test/index.php`, Apache localiza el fichero `index.php`, se lo pasa al intérprete de PHP, PHP lo lee, lo ejecuta de principio a fin, devuelve el HTML y **termina**. En la petición siguiente se repite todo. PHP está pensado así: cada petición empieza de cero.

Una aplicación Java no funciona de esa manera. Su código se carga **una vez** dentro de una JVM que se queda encendida, y a partir de ahí esa misma JVM atiende miles de peticiones seguidas, reutilizando lo que ya tiene en memoria: las clases cargadas, las conexiones abiertas con la base de datos, las sesiones de los usuarios. Alguien tiene que arrancar esa JVM, cargar en ella las aplicaciones, recibir las peticiones HTTP, entregárselas al código correcto y devolver la respuesta. Ese «alguien» es el servidor de aplicaciones.

Una analogía: Apache con PHP se parece a una ventanilla donde cada cliente trae su formulario y el funcionario lo resuelve de principio a fin. Un servidor de aplicaciones se parece más a una cocina de restaurante: la cocina está montada y encendida todo el día, con los fuegos, los cocineros y los ingredientes listos, y lo que llega son comandas que se reparten entre los cocineros. Montar la cocina cuesta (Tomcat tarda unos segundos en arrancar y ocupa memoria aunque nadie le pida nada), pero después cada comanda sale rápido.

### 1.2 Servidor web, servidor de aplicaciones y contenedor de servlets

Estos tres términos se mezclan con frecuencia. Conviene separarlos:

| | Servidor web | Contenedor de servlets | Servidor de aplicaciones completo |
|---|---|---|---|
| Qué hace | Sirve ficheros y pasa peticiones a intérpretes o a otros servidores | Ejecuta componentes web Java (servlets y JSP) | Ejecuta componentes web Java y además ofrece servicios empresariales: transacciones distribuidas, mensajería, inyección de dependencias completa |
| Ejemplos | Apache HTTP Server, Nginx | Apache Tomcat, Jetty | WildFly, GlassFish, Payara, Open Liberty |
| Proceso | Arranca procesos o hilos ligeros | Una JVM siempre encendida | Una JVM siempre encendida, más grande |
| En este módulo | Apache (UD1 y UD2) | **Tomcat (esta unidad)** | No se usa |

Las especificaciones que dicen cómo debe comportarse una aplicación web Java se llaman **Jakarta EE** (antes Java EE). Un **servlet** es una clase Java que recibe una petición HTTP y genera una respuesta; una **JSP** (*Jakarta Server Pages*) es una página HTML con trozos de Java dentro, que el servidor convierte en un servlet la primera vez que se pide. Las dos cosas se desarrollan en el apartado 6.

Tomcat implementa solo una parte de Jakarta EE: la necesaria para servlets, JSP, WebSocket y poco más. Por eso, siendo estrictos, Tomcat es un **contenedor de servlets**. En el lenguaje de los currículos y de las ofertas de empleo se le llama también «servidor de aplicaciones», y así lo llamaremos en estos apuntes, sabiendo que es el más ligero de la familia.

### 1.3 Cómo está hecho Tomcat: sus componentes

Tomcat está formado por tres piezas principales, que conviene reconocer por su nombre porque aparecen en los ficheros de configuración y en los registros:

- **Coyote** es la pieza que **escucha en la red**. Abre el puerto, acepta las conexiones, entiende el protocolo (HTTP o AJP) y convierte cada petición en un objeto Java. Cada puerto en el que escucha Tomcat se configura como un **conector** (*Connector*). Cuando en el registro aparece `http-nio-8080`, es Coyote diciendo que tiene un conector HTTP en el puerto 8080.
- **Catalina** es el **contenedor de servlets** propiamente dicho. Recibe de Coyote la petición ya convertida, decide a qué aplicación y a qué servlet le toca, se la entrega y devuelve la respuesta. Es tan central que el directorio y las variables de Tomcat llevan su nombre (`CATALINA_HOME`, `CATALINA_BASE`, `catalina.sh`).
- **Jasper** es el **motor de JSP**. Cuando se pide una página `.jsp`, Jasper la traduce a código Java, la compila y la deja convertida en un servlet que Catalina ya sabe ejecutar.

Dentro de Catalina la configuración se organiza como una serie de cajas, unas dentro de otras. Esta jerarquía es la estructura del fichero principal de configuración, `server.xml`, que se estudia en el apartado 2:

```plaintext
Server                      ← el proceso Tomcat entero (una JVM)
└── Service "Catalina"      ← agrupa conectores con el motor que atiende sus peticiones
    ├── Connector :8080     ← Coyote: una puerta de entrada (HTTP en el 8080)
    └── Engine              ← el motor que procesa las peticiones de esos conectores
        └── Host "localhost"     ← un sitio virtual (como un VirtualHost de Apache)
            ├── Context /             ← una aplicación web (la raíz)
            ├── Context /manager      ← otra aplicación (el gestor)
            └── Context /estadisticas ← la aplicación de Solvia, al final de la unidad
```

Un **Host** de Tomcat cumple el mismo papel que un sitio virtual de Apache: responde a un nombre. Un **Context** es una **aplicación web** concreta, que vive bajo una ruta (`/manager`, `/estadisticas`). Cuando lleguemos a la configuración, cada etiqueta XML será una de estas cajas.

### 1.4 Los servicios que Tomcat da a las aplicaciones

El código de una aplicación Java no abre puertos, no crea hilos ni gestiona usuarios: se lo pide al servidor. Estos son los servicios que Tomcat proporciona y en qué apartado se trabajan:

| Servicio | Qué hace por la aplicación | Dónde se configura | Apartado |
|---|---|---|---|
| Conectores | Escuchar en un puerto y entender HTTP o AJP | `server.xml` (`<Connector>`) | 2 y 4 |
| Gestión de hilos | Atender varias peticiones a la vez, cada una en un hilo de un grupo (*pool*) de tamaño limitado | `server.xml` (atributo `maxThreads`) | 7 |
| Ciclo de vida de las aplicaciones | Desplegar, arrancar, parar, recargar y retirar aplicaciones sin apagar el servidor | `server.xml` (`<Host>`) y el gestor | 3 |
| Sesiones | Recordar a un usuario entre una petición y la siguiente (cookie `JSESSIONID`) | `context.xml` | 6 |
| Recursos JNDI y conexiones a BD | Ofrecer a la aplicación un grupo de conexiones a la base de datos ya abiertas (*DataSource*), para que el código no guarde contraseñas | `context.xml` (`<Resource>`) | 6 |
| Seguridad | Usuarios, contraseñas y roles (*Realm*); restricciones por dirección IP (*Valve*) | `tomcat-users.xml`, `server.xml`, `context.xml` | 5 |
| Registro | Registro de arranque y errores, y registro de accesos | `logging.properties`, `server.xml` | 1 y 7 |
| JSP | Traducir y compilar páginas `.jsp` | `web.xml` global | 6 |

Esta tabla resume la CE 3.a: «los componentes y el funcionamiento de los servicios proporcionados por el servidor de aplicaciones».

### 1.5 El recorrido de una petición

Así viaja una petición a `http://localhost:8080/` por dentro de Tomcat:

1. El navegador (o `curl`) abre una conexión TCP con el puerto 8080.
2. **Coyote**, a través del conector HTTP, acepta la conexión, lee la petición y la convierte en un objeto Java.
3. Coyote toma un **hilo** libre del grupo de hilos y le encarga la petición. Si todos los hilos están ocupados, la petición espera en una cola.
4. **Catalina** mira la cabecera `Host` para elegir el **Host** y la ruta para elegir el **Context** (la aplicación). La ruta `/` corresponde a la aplicación raíz, `ROOT`.
5. Dentro de la aplicación, Catalina busca qué servlet atiende esa ruta. Para un fichero estático como `index.html` lo atiende un servlet que trae Tomcat de serie, el *DefaultServlet*.
6. El servlet genera la respuesta; Catalina se la devuelve a Coyote, que la escribe en la conexión. El hilo queda libre para la siguiente petición.
7. Tomcat anota la petición en su registro de accesos.

Lo importante es la idea de los pasos 3 y 6: **el número de peticiones simultáneas que puede atender Tomcat está limitado por el número de hilos**. Esto vuelve a aparecer en las pruebas de rendimiento.

### 1.6 Qué versión de Tomcat y de Java

Las versiones de Tomcat van ligadas a versiones de la especificación y de Java. Las que importan hoy son estas:

| Tomcat | Especificación | Paquete Java de las clases de servlet | Java mínimo |
|---|---|---|---|
| 9.0 | Java EE 8 | `javax.servlet` | 8 |
| **10.1** | **Jakarta EE 10** | **`jakarta.servlet`** | **11** |
| 11.0 | Jakarta EE 11 | `jakarta.servlet` | 17 |

En estos apuntes se usa **Tomcat 10.1**, porque es la versión que empaqueta Ubuntu 24.04 (paquete `tomcat10`) y se actualiza con `apt` como el resto del sistema. Con ella se usa **OpenJDK 21**, que es el Java que Ubuntu 24.04 instala por defecto.

El cambio de `javax` a `jakarta` es la razón de muchos errores al copiar ejemplos de Internet. Cuando Oracle cedió Java EE a la Fundación Eclipse, la especificación pasó a llamarse Jakarta EE y, desde Jakarta EE 9, sus paquetes cambiaron de nombre: lo que era `javax.servlet.http.HttpServlet` pasó a ser `jakarta.servlet.http.HttpServlet`. Un servlet escrito para Tomcat 9 o anteriores **no funciona en Tomcat 10** sin cambiar esas líneas `import`. Si encuentras un tutorial con `import javax.servlet...`, está escrito para una versión anterior.

### 1.7 Ejemplo resuelto: instalar Tomcat en Ubuntu 24.04

**Paso 1. Actualizar la lista de paquetes.** `apt update` descarga la lista actualizada de versiones disponibles, para instalar la última revisión de seguridad.

```bash
sudo apt update
```

**Paso 2. Instalar Tomcat.**

```bash
sudo apt install tomcat10
```

El paquete `tomcat10` arrastra lo que necesita: `tomcat10-common` (los programas de Tomcat), `libtomcat10-java` (sus bibliotecas) y, si no hay ningún Java instalado, `default-jre-headless`, que en Ubuntu 24.04 es OpenJDK 21. *Headless* significa «sin cabeza»: Java sin las bibliotecas de ventanas, que un servidor no necesita.

Ubuntu ofrece además otros paquetes de Tomcat que **no** se instalan ahora:

| Paquete | Qué trae | ¿Se instala? |
|---|---|---|
| `tomcat10-admin` | Las aplicaciones de gestión (*manager* y *host-manager*) | En el apartado 3, cuando se sepa protegerlas |
| `tomcat10-examples` | Aplicaciones de ejemplo de servlets y JSP | No: en un servidor real son código que nadie necesita y que amplía lo que se puede atacar |
| `tomcat10-docs` | La documentación de Tomcat como aplicación web | No: la documentación oficial está en Internet |
| `tomcat10-user` | Herramientas para crear instancias privadas de Tomcat de un usuario | No |

**Paso 3. Comprobar que el servicio está en marcha.** Al instalarse, el servicio `tomcat10` queda normalmente arrancado y activado para arrancar con el sistema, pero hay que comprobarlo, no suponerlo. `systemctl is-active` responde con una sola palabra:

```bash
systemctl is-active tomcat10
```

```text
active
```

Si responde `inactive` o `failed`, arráncalo con `sudo systemctl start tomcat10` y mira la causa en el registro (apartado 1.9). Para ver el estado completo, con el número de proceso y la memoria que ocupa, usa `systemctl status tomcat10`; la línea que importa es la que empieza por `Active:` y debe decir `active (running)`. Se sale de esa vista con la tecla `q`.

**Paso 4. Ver qué versión se ha instalado.** El programa `version.sh` de Tomcat informa de la versión de Tomcat y de la JVM con la que se ejecuta:

```bash
/usr/share/tomcat10/bin/version.sh
```

```text
Server version: Apache Tomcat/10.1.61 (Ubuntu)
Server built:   Nov 4 2026 01:02:43 UTC
Server number:  10.1.61.0
OS Name:        Linux
OS Version:     6.18.44-fc-v1362
Architecture:   amd64
JVM Version:    21.0.13.1+2-1-24.04.1-Ubuntu
JVM Vendor:     Ubuntu
APR loaded:     true
APR Version:    1.7.2
Tomcat Native:  2.0.16
OpenSSL (APR):  OpenSSL 3.0.13 30 Jan 2024
```

La línea `OS Version` muestra la versión del núcleo de Linux de tu máquina y será distinta. Las líneas `APR` y `Tomcat Native` indican que Tomcat ha encontrado una biblioteca opcional que le permite usar OpenSSL directamente; para esta unidad no tiene importancia.

**Paso 5. Comprobar en qué puerto escucha.** `ss` lista los puertos abiertos: `-l` solo los que están escuchando, `-t` solo TCP, `-n` muestra números en lugar de nombres y `-p` muestra qué programa tiene cada puerto (por eso necesita `sudo`). Con `grep java` nos quedamos con las líneas del proceso de Tomcat, que es un programa Java:

```bash
sudo ss -ltnp | grep java
```

```text
LISTEN 0      100          0.0.0.0:8080       0.0.0.0:*    users:(("java",pid=1786,fd=39))
```

Tomcat escucha en el **8080**. La dirección `0.0.0.0` (o `*` en algunas máquinas) significa **todas las interfaces de red**: de momento, cualquiera que llegue a la máquina por la red puede hablar con Tomcat. En el apartado 4 eso se cerrará para que solo se pueda llegar a Tomcat desde la propia máquina, a través de Apache.

**Paso 6. Hacer una petición.** Primero solo las cabeceras, con `curl -I`:

```bash
curl -I http://localhost:8080/
```

```text
HTTP/1.1 200 
Accept-Ranges: bytes
ETag: W/"1905-1796750051883"
Last-Modified: Tue, 08 Dec 2026 17:14:11 GMT
Content-Type: text/html
Content-Length: 1905
Date: Tue, 08 Dec 2026 17:14:35 GMT
```

Dos detalles distinguen esta respuesta de las de Apache. La línea de estado dice `HTTP/1.1 200` sin el `OK` detrás: Tomcat no envía la frase de estado, que HTTP/1.1 permite omitir. Y **no hay cabecera `Server`**: Tomcat 10.1, tal y como viene, no anuncia su nombre ni su versión en las cabeceras. Eso no significa que no los revele en ningún sitio, como se verá en el paso 7.

Ahora la página completa:

```bash
curl -s http://localhost:8080/ | grep -i "<h1>"
```

```text
<h1>It works !</h1>
```

La opción `-s` (*silent*) quita la barra de progreso de `curl`. La página que responde es `/var/lib/tomcat10/webapps/ROOT/index.html`, la página de bienvenida del paquete de Ubuntu. Si la abres entera verás que explica dónde están `CATALINA_HOME` y `CATALINA_BASE`; esos dos directorios son el punto de partida del apartado 2.

**Paso 7. Pedir algo que no existe.** Una petición a una ruta inexistente devuelve un `404` con una página de error generada por Tomcat. Con `grep -o` nos quedamos solo con el texto que buscamos dentro de la página:

```bash
curl -s http://localhost:8080/noexiste | grep -o "Apache Tomcat/[0-9.]*"
```

```text
Apache Tomcat/10.1.61
```

La página de error **sí revela el nombre y la versión exacta del servidor**. Cualquiera que pida una ruta inventada sabe qué versión de Tomcat tienes y puede buscar sus vulnerabilidades conocidas. Ocultarlo es una de las medidas del apartado 5.

### 1.8 Dónde ha quedado cada cosa

El paquete de Ubuntu reparte Tomcat en varios directorios del sistema, siguiendo las normas de Linux: los programas en `/usr/share`, la configuración en `/etc`, los datos en `/var/lib` y los registros en `/var/log`. Es una organización distinta de la que verás en tutoriales que descargan Tomcat comprimido de su web, donde todo está dentro de una sola carpeta.

```plaintext
/usr/share/tomcat10/    ← CATALINA_HOME: los programas de Tomcat (bin/, lib/)
/var/lib/tomcat10/      ← CATALINA_BASE: la instancia que se ejecuta
├── conf → /etc/tomcat10        ← configuración (enlace)
├── lib/                        ← bibliotecas añadidas por el administrador
├── logs → /var/log/tomcat10    ← registros (enlace)
├── webapps/                    ← las aplicaciones desplegadas
│   └── ROOT/                   ← la aplicación raíz (la página «It works !»)
└── work → /var/cache/tomcat10  ← ficheros temporales (JSP compiladas)
```

Las flechas `→` indican **enlaces simbólicos**: `/var/lib/tomcat10/conf` no es una carpeta de verdad, sino un acceso directo a `/etc/tomcat10`. Para qué sirve cada directorio y cada fichero es el contenido del apartado 2.

### 1.9 Los registros del arranque

Cuando Tomcat no arranca, o arranca pero una aplicación falla, la explicación está en sus registros. En Ubuntu hay dos sitios donde mirar.

El primero es `/var/log/tomcat10/`. Ahí Tomcat deja un fichero por día con los mensajes del servidor (`catalina.AAAA-MM-DD.log`) y otro con las peticiones atendidas (`localhost_access_log.AAAA-MM-DD.txt`):

```bash
ls /var/log/tomcat10/
```

```text
catalina.2026-12-08.log  localhost_access_log.2026-12-08.txt
```

Las primeras líneas de `catalina` son la tarjeta de identidad del arranque. Con `head -n 3` se ven solo las tres primeras líneas, y el asterisco `*` sustituye la fecha para no tener que escribirla:

```bash
sudo head -n 3 /var/log/tomcat10/catalina.*.log
```

```text
08-Dec-2026 17:14:23.571 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Server version name:   Apache Tomcat/10.1.61 (Ubuntu)
08-Dec-2026 17:14:23.578 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Server built:          Nov 4 2026 01:02:43 UTC
08-Dec-2026 17:14:23.578 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Server version number: 10.1.61.0
```

Cada línea lleva la fecha y la hora, el **nivel** del mensaje (`INFO` es informativo; `WARNING` es un aviso; `SEVERE` es un error grave), el hilo que lo escribe entre corchetes, la clase Java que lo emite y el mensaje. Las dos líneas que confirman que el arranque ha ido bien son estas:

```bash
sudo grep -E "Starting ProtocolHandler|Server startup" /var/log/tomcat10/catalina.*.log
```

```text
08-Dec-2026 17:14:25.422 INFO [main] org.apache.coyote.AbstractProtocol.start Starting ProtocolHandler ["http-nio-8080"]
08-Dec-2026 17:14:25.431 INFO [main] org.apache.catalina.startup.Catalina.start Server startup in [1573] milliseconds
```

La primera es **Coyote** abriendo el conector HTTP en el 8080. La segunda es **Catalina** anunciando que el servidor está listo y cuánto ha tardado en arrancar: un segundo y medio en esta máquina. Es la «cocina encendiéndose» del apartado 1.1.

El segundo sitio es el diario de `systemd`, que recoge todo lo que Tomcat escribe por pantalla, incluidos los errores que impiden que llegue a crear su propio registro. `-u` elige el servicio y `-n 20` muestra las últimas veinte líneas:

```bash
sudo journalctl -u tomcat10 -n 20
```

Si Tomcat no arranca, mira primero aquí.

### 1.10 Caso práctico sobre Solvia: ¿le cabe Tomcat a tu servidor?

Antes de añadir un servicio a un servidor que ya está en uso hay que hacerse dos preguntas: si le queda memoria y si el puerto está libre. Estas dos comprobaciones se hacen igual en cualquier servidor.

**La memoria.** `free -h` muestra la memoria total, la usada y la disponible, en unidades legibles (`-h`, *human*). Hazlo antes de instalar Tomcat y apunta la columna `available`. Después, mira cuánto ocupa el proceso de Tomcat: `ps` con `-C java` muestra los procesos que se llaman `java`, y `-o` elige las columnas (usuario, memoria residente en KiB y orden):

```bash
ps -C java -o user,rss,comm
```

```text
USER       RSS COMMAND
tomcat   141976 java
```

En la máquina de pruebas, Tomcat recién arrancado y sin aplicaciones propias ocupa unos 140 MB (`141976` KiB). Con aplicaciones cargadas y tráfico subirá. Fíjate también en la columna `USER`: Tomcat **no se ejecuta como `root`**, sino como un usuario propio, `tomcat`, que el paquete crea al instalarse. Si alguien consiguiera ejecutar código a través de una aplicación, lo haría con los permisos limitados de ese usuario.

Para Solvia, la pregunta es si Apache, PHP, MariaDB y Tomcat caben juntos en la memoria de tu máquina virtual con margen. Si la columna `available` de `free -h` queda por debajo de unos 200 MB con todo arrancado, la máquina va justa y habrá que darle más memoria en VirtualBox o limitar la de Tomcat (apartado 7).

**El puerto.** Tomcat ha ocupado el 8080 **de la máquina virtual**, y no choca con Apache, que está en el 80 y el 443. Pero hay otro 8080 en juego. Si tu máquina virtual usa la red NAT de VirtualBox, lo más probable es que tengas una regla de reenvío de puertos que lleva el **8080 de Windows** (el anfitrión) al **80 de la máquina virtual**, que es Apache. Por eso, si escribes `http://localhost:8080` en el navegador de Windows, **verás Solvia servida por Apache, no Tomcat**. Son dos 8080 distintos en dos máquinas distintas:

```plaintext
Windows (anfitrión)                    Máquina virtual Ubuntu
localhost:8080  ──reenvío VirtualBox──▶  puerto 80   → Apache (Solvia)
                                          puerto 8080 → Tomcat (solo se ve desde dentro)
```

En esta unidad no hace falta ver Tomcat desde Windows: las comprobaciones se hacen con `curl` dentro de la máquina virtual, y a partir del apartado 4 todo lo de Tomcat se verá a través de Apache, en `https://solvia.test`. Precisamente el objetivo final es que nadie pueda hablar con el 8080 de Tomcat desde fuera.

### 1.11 ⚖️ Alternativa y criterio

Hay dos formas habituales de instalar Tomcat en Linux: el **paquete de la distribución** (`apt install tomcat10`), que es lo que se hace en estos apuntes, o el **archivo comprimido oficial** que se descarga de la web de Apache Tomcat y se descomprime en una carpeta (normalmente `/opt/tomcat`).

El archivo oficial tiene la ventaja de que trae la última versión publicada en cuanto sale y de que su estructura es la que describen la documentación oficial y la mayoría de tutoriales: todo dentro de una carpeta. A cambio, el administrador se encarga de todo lo demás: crear el usuario `tomcat`, escribir el servicio de `systemd`, ajustar los permisos y, sobre todo, **acordarse de descargar e instalar cada versión nueva cuando sale una corrección de seguridad**.

**Criterio:** en un servidor que administra una sola persona o un equipo pequeño, se prefiere el paquete de la distribución, porque las actualizaciones de seguridad llegan con el `apt upgrade` de siempre, el servicio ya viene preparado para ejecutarse con un usuario sin privilegios, y la configuración queda en `/etc` con el resto. El archivo oficial se justifica cuando se necesita una versión que la distribución no ofrece, o varias versiones distintas en la misma máquina. Lo que nunca se justifica es una instalación descargada a mano que nadie actualiza: es la forma más común de acabar con un Tomcat vulnerable durante años.

### 1.12 ⚠️ Errores comunes

**Comprobar Tomcat desde el navegador de Windows con `localhost:8080`.** Si tu máquina virtual reenvía el 8080 de Windows al 80 de Ubuntu, lo que aparece es Solvia (Apache), y se concluye por error que «Tomcat sirve Solvia» o que «Tomcat no arranca». Se reconoce porque la página es la de Solvia y no la de «It works !». Se arregla comprobando Tomcat con `curl http://localhost:8080/` **dentro** de la máquina virtual.

**Copiar un servlet de Internet con `import javax.servlet`.** En Tomcat 10 la aplicación se despliega, pero al pedirla aparece un error `404` o una excepción `ClassNotFoundException` o `NoClassDefFoundError` en el registro que menciona `javax/servlet`. Se arregla cambiando `javax.servlet` por `jakarta.servlet` en los `import` y volviendo a compilar.

**Arrancar Tomcat a mano con `startup.sh` usando `sudo`.** Así Tomcat se ejecuta como `root`, crea ficheros que luego el usuario `tomcat` no puede tocar y, si se rompe algo, se rompe con todos los permisos. Con el paquete de Ubuntu, Tomcat se arranca, se para y se reinicia **siempre** con `systemctl`.

### 1.13 💡 Nota técnica

Además del conector HTTP, Tomcat puede abrir un conector **AJP** (*Apache JServ Protocol*), un protocolo binario pensado para que Apache le pase peticiones de forma más compacta. En 2020 se publicó una vulnerabilidad grave en ese conector, conocida como **Ghostcat** (CVE-2020-1938), que permitía a un atacante leer ficheros de las aplicaciones a través del puerto AJP, que en aquella época venía abierto por defecto. Desde entonces el conector AJP viene **desactivado** (comentado en `server.xml`) y, si se activa, exige por defecto una contraseña compartida (atributo `secret`) y escucha solo en la propia máquina. Lo comprobarás en el apartado 2 al leer tu `server.xml`. Es un buen ejemplo de una idea que se repite en toda la unidad: **lo que no se usa, no se deja abierto**. Muchos tutoriales antiguos (Tomcat 6 o 7) todavía muestran el conector AJP activo en el puerto 8009 sin protección: hoy no se debe copiar así.

### 1.14 Comprueba lo que has entendido

**1. ¿Por qué Apache no puede ejecutar la aplicación «estadisticas» igual que ejecuta Solvia?**
Porque Solvia es PHP, que Apache entrega a un intérprete que ejecuta el fichero y termina en cada petición. «estadisticas» es Java: necesita una JVM que esté siempre en marcha con la aplicación cargada, y eso lo proporciona un servidor de aplicaciones como Tomcat.

**2. En el registro aparece `Starting ProtocolHandler ["http-nio-8080"]`. ¿Qué componente de Tomcat lo escribe y qué significa?**
Coyote, el componente que escucha en la red. Significa que ha abierto el conector HTTP en el puerto 8080 y que Tomcat ya acepta peticiones por él.

**3. `curl -I http://localhost:8080/` no muestra cabecera `Server`. ¿Quiere decir que nadie puede saber qué versión de Tomcat tienes?**
No. La página de error que Tomcat genera (por ejemplo, para un `404`) incluye el nombre y la versión exacta. Ocultarla requiere configuración, que se ve en el apartado 5.

**4. Un compañero instala Tomcat, abre `http://localhost:8080` en el navegador de Windows y ve Solvia. Dice que Tomcat «está sirviendo PHP». ¿Qué está pasando?**
Está viendo Apache, no Tomcat. El 8080 de Windows está reenviado al 80 de la máquina virtual, donde escucha Apache. El 8080 de Tomcat es el de la máquina virtual y se comprueba desde dentro, con `curl`.

**5. ¿Qué tienen en común un sitio virtual de Apache y un `Host` de Tomcat, y qué es un `Context`?**
Los dos agrupan lo que se sirve bajo un nombre de servidor. Un `Context` es una aplicación web concreta dentro de un `Host`, que vive bajo una ruta como `/manager` o `/estadisticas`.

---

> **Apartados 2 a 8, en preparación.** Se publicarán aquí próximamente: la estructura de configuración de Tomcat, el despliegue de aplicaciones, la cooperación entre Apache y Tomcat, la seguridad, los componentes web, las pruebas de funcionamiento y rendimiento y la documentación, además del glosario y las referencias. Mientras tanto, el apartado 1 ya se puede estudiar completo.
