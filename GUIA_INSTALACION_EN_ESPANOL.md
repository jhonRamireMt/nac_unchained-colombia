# Guía en español: de open-my-nac a NAC Unchained

Esta guía explica cómo conectarse a un NAC ya desbloqueado con **open-my-nac**
y cómo instalar y probar, por separado, las funciones de **NAC Unchained**.
Está basada en las copias locales de ambos proyectos; las opciones y versiones
admitidas pueden cambiar en futuras publicaciones.

## 1. Qué hace cada proyecto

- [open-my-nac](./open-my-nac/README.md) utiliza una placa ESP32-S3 para obtener
  acceso root al NAC e instalar SSH. Su guía en español está en
  [README.es.md](./README.es.md).
- [NAC Unchained](./nac_unchained/README.md) instala mejoras opcionales en el
  sistema del NAC, como pantalla completa o mapas en el cuadro de instrumentos.
  Requiere que el acceso root ya esté disponible.

**Tener acceso root no significa que el NAC sea compatible con todas las
funciones.** Confirma la compatibilidad antes de instalar nada.

## 2. Antes de empezar

### Compatibilidad

La versión de NAC Unchained revisada está dirigida a **NAC Wave 4 HW19 y HW21**
y reconoce estos firmware:

- `44.07.33.32`
- `44.07.05.22`
- `44.06.44.22`
- `44.02.16.52`

**No instales NAC Unchained en Wave 2.** El autor advierte que podría dejar la
unidad inutilizable. Tampoco supongas que otras generaciones son compatibles.

Las pruebas principales del proyecto se realizaron en un **Peugeot 3008 P84**.
Hay reportes de usuarios con otros coches y firmware, pero reconocer el firmware
no garantiza que todas las funciones trabajen bien en tu vehículo.

Antes de continuar, identifica marca, modelo, año, generación NAC, hardware,
firmware, tipo de pantalla y cámaras. Si tienes dudas, detente hasta confirmarlos.

### Seguridad y preparación

- Trabaja con el coche estacionado y con alimentación estable. No manipules el
  sistema ni pruebes funciones mientras conduces.
- No modifiques el bootloader ni el kernel. No hay garantía de recuperación si
  la unidad deja de funcionar.
- Comprueba que tienes el firmware oficial correcto y un procedimiento de
  recuperación adecuado. Una reinstalación de firmware puede eliminar root,
  pero no garantiza recuperar cualquier fallo.
- No mezcles estas modificaciones con funciones similares de otros autores: sus
  interacciones no están verificadas.
- open-my-nac documenta que SSH queda accesible como **root sin contraseña**.
  Cualquier persona que alcance esa red podría controlar el NAC. Usa una red
  controlada y asegura SSH antes de conectarlo a otras redes.
- No instales todas las funciones de golpe. Prueba una, reinicia cuando
  corresponda y verifica su comportamiento antes de pasar a la siguiente.

## 3. Conectar el Mac o PC al NAC después de open-my-nac

Se supone que ya completaste la instalación de open-my-nac y que su página
muestra que el proceso terminó.

1. Deja conectado el ESP32-S3 y conecta el NAC a la red **`OPEN-MY-NAC`**.
2. Conecta el Mac a esa misma red.
3. En el Mac, abre <http://192.168.4.1>. La página del ESP32 muestra el estado,
   una terminal y la dirección IP asignada al NAC.
4. Anota la **IP del NAC**. No es `192.168.4.1`: esa dirección corresponde al
   ESP32. En los comandos siguientes, sustituye `IP_DEL_NAC` por la IP anotada.
5. Abre Terminal en el Mac y ejecuta:

   ```sh
   ssh root@IP_DEL_NAC
   ```

6. Si SSH pregunta por la identidad del equipo, verifica la huella antes de
   aceptarla. Si no puedes verificarla, no continúes.
7. Una vez dentro del NAC, ejecuta:

   ```sh
   id
   cat /etc/os-release
   df -h /var/temp /opt
   ```

`id` debe mostrar `uid=0`. El archivo `os-release` ayuda a identificar el
firmware, pero la comprobación de NAC Unchained en el paso 5 también verifica
archivos concretos. `df` muestra el espacio disponible; la copia completa del
proyecto sin el historial de Git ocupa varias decenas de megabytes, y la
instalación necesita espacio adicional.

La terminal web del ESP32 también sirve para ejecutar comandos en el NAC. Para
la copia del paso siguiente se usa SSH desde una terminal del Mac.

## 4. Copiar NAC Unchained al NAC

Estas instrucciones usan la carpeta local `nac_unchained` situada junto a esta
guía. Copian el proyecto completo **sin el historial `.git`**.

**Primera instalación solamente:** si ya existe `/var/temp/NAC_UNCHAINED` en el
NAC, no lo sobrescribas con este procedimiento. Consulta primero
[Actualizar NAC Unchained](#8-actualizar-nac-unchained).

Abre **otra ventana de Terminal en el Mac**, no dentro de la sesión SSH, y
ejecuta lo siguiente sustituyendo `IP_DEL_NAC`:

```sh
tar -C /Users/jramirezbermeo/Desktop/nac/nac_unchained \
  --exclude .git -cf - . |
ssh root@IP_DEL_NAC 'test ! -e /var/temp/NAC_UNCHAINED && mkdir -p /var/temp/NAC_UNCHAINED && tar -xf - -C /var/temp/NAC_UNCHAINED'
```

El comando se niega a copiar si la carpeta de destino ya existe. Si la
transferencia falla, no ejecutes el instalador: revisa la conexión, el espacio y
el contenido de la carpeta antes de intentar nuevamente.

En la terminal **del NAC**, comprueba que llegaron los componentes:

```sh
cd /var/temp/NAC_UNCHAINED
ls
ls _framework
```

Debes ver `install-all.sh`, `uninstall-all.sh`, las carpetas numeradas y
`_framework`. Los instaladores necesitan el proyecto completo; no basta con
copiar una carpeta de función aislada.

## 5. Comprobar el firmware

En la terminal **del NAC**, ejecuta:

```sh
cd /var/temp/NAC_UNCHAINED
. ./_framework/fw-detect.sh
fw_detect
fw_show
```

El resultado debe reconocer por sus archivos uno de los cuatro firmware
listados en esta guía. Si aparece **`NOT recognised`**, si el resultado no
coincide con lo que esperabas o si no has confirmado que tu unidad sea Wave 4,
**detente**. No fuerces la instalación.

La detección ayuda a evitar combinaciones incorrectas, pero no garantiza la
compatibilidad de un coche, pantalla o cámara concretos.

## 6. Instalar y probar una función a la vez

Todos los comandos de esta sección se ejecutan **en el NAC**, como root y desde:

```sh
cd /var/temp/NAC_UNCHAINED
```

Para cada función:

1. Lee su descripción y sus restricciones.
2. Ejecuta solo el comando de esa función.
3. Revisa el firmware que muestra el instalador y confirma con `y` únicamente
   si corresponde a tu unidad.
4. Si aparece `FAILED`, `ERROR` o `NOT INSTALLED COMPLETELY`, detente y revisa
   el mensaje. No des por exitosa una instalación parcial.
5. Si el instalador ofrece reiniciar, acepta solo cuando sea seguro hacerlo.
   Tras el reinicio se perderá la sesión SSH: vuelve a conectarte.
6. Comprueba la función con el vehículo estacionado antes de instalar otra.

Los comandos usan `install-all.sh` con un número para instalar una sola función.
El menú interactivo también está disponible con `sh install-all.sh`.

### 01. Inicio automático de Android Auto

Inicia Android Auto al conectar el teléfono por cable, de forma similar a
CarPlay.

```sh
sh install-all.sh 01
```

**Prueba:** conecta un teléfono Android compatible por USB y verifica que
Android Auto arranque automáticamente. El instalador individual de 01 indica
que no necesita reinicio; sigue cualquier indicación que muestre el asistente.

### 02. Android Auto y CarPlay inalámbricos

Utiliza el punto de acceso Wi-Fi del propio NAC, sin un adaptador externo.

```sh
sh install-all.sh 02
```

**Después de reiniciar:**

1. Activa el punto de acceso Wi-Fi desde el menú del NAC.
2. Conecta el teléfono a ese punto de acceso.
3. Para Android Auto, activa **“Start head unit server”** en los ajustes de
   desarrollador de Android Auto del teléfono.
4. Inicia la conexión y comprueba imagen, audio y respuesta.

El NAC no puede usar esta función mientras está conectado como cliente a otra
red Wi-Fi. Al cambiar desde `OPEN-MY-NAC` al punto de acceso del NAC, la sesión
SSH puede interrumpirse; para volver a acceder tendrás que conectar el Mac a la
red apropiada y averiguar la dirección del NAC en ella.

El Wi-Fi del NAC es de 2,4 GHz y puede presentar retrasos o cortes. Durante una
sesión inalámbrica Android Auto se desactiva Bluetooth en el NAC, por lo que las
llamadas Bluetooth del coche pueden no estar disponibles. Consulta las
[limitaciones y ajustes de 02](./nac_unchained/02_Wireless_AA_CarPlay/README.md).

### 03. Pantalla completa

Muestra Android Auto y CarPlay en toda la pantalla de 1920 × 720, sin los
paneles laterales del NAC.

```sh
sh install-all.sh 03
```

**Prueba:** conecta el teléfono, abre Android Auto o CarPlay y comprueba los
bordes, la respuesta táctil y los controles. Si hay retrasos o problemas
visuales, existen ajustes específicos en la
[documentación de 03](./nac_unchained/03_True_Fullscreen/README.md); no los
actives si no tienes el problema correspondiente.

### 04. Mapa de Android Auto en el cuadro: alternativa antigua

Muestra en el cuadro una imagen del mapa de Android Auto. El proyecto considera
que **06 es la alternativa preferida**.

```sh
sh install-all.sh 04
```

**Prueba:** conecta Android Auto y selecciona una vista de navegación en el
cuadro.

**04 y 06 son alternativas y no deben instalarse juntas.** Para cambiar de una a
otra, desinstala primero la instalada y reinicia. No combines 04 con el ajuste
`AA_LOW_RES=1` de 03: el mapa puede aparecer pequeño y con bandas negras.

### 05. Fluidez y respuesta táctil

Mejora la fluidez y la respuesta táctil, permite hasta 60 fps en Android Auto y
arrastrar con el dedo el mapa de CarPlay.

```sh
sh install-all.sh 05
```

**Prueba:** después de reiniciar, desplázate por los menús y mapas y verifica
que la imagen y el tacto respondan correctamente.

### 06. Mapa del teléfono en el cuadro de instrumentos

Muestra el mapa de Android Auto o CarPlay en el cuadro. No la instales si ya
tienes 04: primero elimina 04 y reinicia.

```sh
sh install-all.sh 06
```

El asistente pregunta qué configuración corresponde al coche. Lee los nombres
en pantalla y elige la que corresponda. Hay bases para determinados 3008/5008,
508, C5 Aircross, 2008 y Corsa F; si tu coche no aparece, Enter aplica los
ajustes generales en una primera instalación. En una reinstalación, Enter
conserva los ajustes existentes.

**Prueba:** reinicia con el teléfono desconectado, vuelve a conectarlo y
selecciona la vista de navegación del cuadro. Comprueba las vistas y que el
marcador no quede cortado.

Con CarPlay, las indicaciones de giro en el cuadro requieren el iPhone por
cable. Apple Maps y Google Maps proporcionan indicaciones; Waze en CarPlay
muestra el mapa, pero no esas indicaciones. Algunos adaptadores inalámbricos
externos no admiten la segunda pantalla. Los ajustes y limitaciones están en la
[documentación de 06](./nac_unchained/06_AA_Proxy_Cluster_Map/README.md).

### 07. Reducir servicios de diagnóstico

Desactiva por defecto cinco servicios que registran mediciones de diagnóstico,
con el objetivo de reducir la carga del procesador.

```sh
sh install-all.sh 07
```

En el código de la versión anterior visible del proyecto, los cinco eran:

| Servicio | Mediciones |
|---|---|
| `top.service` | Procesos y CPU. |
| `topmem.service` | Memoria de los procesos. |
| `conn-mqtt-healthy-monitor.service` | Estado de red, rutas y servicios. |
| `ovip-sys-gmem-info.service` | Información de memoria. |
| `ovip-sys-diskfree-statistic.service` | Uso y espacio de disco. |

Se desactiva el **monitor** de MQTT, no necesariamente MQTT. El instalador
actual indica que deja activo por defecto un sexto monitor,
`ovip-core-audio-pulse-monitor.service`. También describe ajustes opcionales
para `CeaService` y los registros DLT, desactivados por defecto.

**Prueba:** después de reiniciar, comprueba el estado real de la versión
instalada:

```sh
sh /opt/nac-unchained/features/07-debloat/feature-apply.sh --status
```

Verifica el funcionamiento normal del NAC. Reducir registros puede limitar la
información disponible para diagnosticar problemas; esta función no es
imprescindible.

### 08. Mejoras de cámara trasera

Amplía y mejora la presentación de la cámara trasera. Está destinada a coches
con **una cámara trasera VP1**; la versión revisada rechaza vehículos VP2 con
cámaras delantera y trasera. En CityPark no queda a pantalla completa.

```sh
sh install-all.sh 08
```

**Prueba:** después de reiniciar, comprueba la imagen y los sensores de
estacionamiento en un lugar seguro. No dependas exclusivamente de la cámara ni
la instales si no puedes identificar tu sistema.

### 09. Temas y menús

Cambia temas y añade SAPPHIRE y CASHMERE.

**Solo para Peugeot.** Para ver los temas nuevos, el autor indica que deben
estar telecodificadas las ocho ambientaciones. Esta guía no cubre telecodificación.

```sh
sh install-all.sh 09
```

**Prueba:** después de reiniciar, abre el menú de temas y comprueba que los
menús e iconos se vean correctamente.

### 10. Información y carátulas de música

Añade información musical y carátulas en determinados cuadros, actualiza las
carátulas y corrige una acumulación de memoria asociada a ellas.

```sh
sh install-all.sh 10
```

**Prueba:** después de reiniciar, reproduce varias canciones y comprueba título,
artista y carátula en el cuadro. Algunas funciones de CarPlay requieren el
iPhone **por cable**. En ciertos cuadros antiguos, Android Auto puede
identificarse como `USB`.

Si también utilizas 06, instala ambas funciones desde la **misma versión** de
NAC Unchained. Consulta los detalles en la
[documentación de 10](./nac_unchained/10_Misc_Stuff/README.md).

## 7. Consultar y desinstalar

Para ver el menú y las funciones marcadas como instaladas:

```sh
cd /var/temp/NAC_UNCHAINED
sh install-all.sh
```

Pulsa Enter sin seleccionar nada para salir.

Para desinstalar mediante el menú:

```sh
sh uninstall-all.sh
```

Selecciona la función, sigue las indicaciones y reinicia cuando corresponda.
También puedes desinstalar una función concreta; por ejemplo, la 03:

```sh
sh uninstall-all.sh 03
```

Después de reiniciar, puedes comprobar la limpieza de una función con su
`check-clean.sh`. Ejemplo para 07:

```sh
sh 07_Debloating/check-clean.sh
```

Conserva una copia del **mismo lanzamiento** que instalaste: un desinstalador
antiguo puede no conocer los componentes de una versión posterior. El proyecto
conserva intencionalmente copias de seguridad de archivos originales en
`/opt/nac-unchained/backup`.

## 8. Actualizar NAC Unchained

No mezcles funciones de diferentes lanzamientos. Para actualizar, el autor
indica:

1. Guarda primero los archivos propios que hayas añadido a la copia anterior.
2. Sustituye la copia de `/var/temp/NAC_UNCHAINED` por el proyecto completo de la
   nueva versión. Verifica cuidadosamente la ruta y el contenido antes de
   eliminar o reemplazar nada.
3. Ejecuta `sh install-all.sh` y selecciona **todas las funciones ya instaladas**
   más las nuevas que quieras.
4. Reinicia y prueba las funciones.

No es necesario desinstalar primero para actualizar. Los ajustes existentes se
conservan según el proyecto; para 06, pulsa Enter cuando pregunte por la base
del coche si deseas mantenerlos.

Para volver a una versión anterior, primero desinstala las funciones con el
desinstalador de la versión actualmente instalada. La desinstalación elimina la
configuración de cada función: guárdala previamente si quieres conservarla.

## Referencias

- [README de open-my-nac en español](./README.es.md).
- [README de NAC Unchained](./nac_unchained/README.md).
- [Funciones y ajustes de 02](./nac_unchained/02_Wireless_AA_CarPlay/README.md).
- [Funciones y ajustes de 03](./nac_unchained/03_True_Fullscreen/README.md).
- [Configuración del mapa de 06](./nac_unchained/06_AA_Proxy_Cluster_Map/README.md).
- [Funciones y ajustes de 10](./nac_unchained/10_Misc_Stuff/README.md).

NAC Unchained se distribuye bajo la licencia
[PolyForm Noncommercial 1.0.0](./nac_unchained/LICENSE): el proyecto prohíbe
su uso comercial. Los derechos de los componentes originales del NAC
pertenecen a sus titulares.
