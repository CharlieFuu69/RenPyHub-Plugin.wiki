<p align="center">
  <img width="100%" height="100%" alt="renpyhub-banner" src="https://github.com/user-attachments/assets/c69c9d56-8cf5-4e39-bc3f-170b5f116c94" />
</p>

<h2 align = "center"> Documentación de Ren'PyHub </h2>

En esta sección verás de manera más detallada el uso de las clases, funciones y ajustes que Ren'PyHub pone a disposición de tu proyecto, lo que ayudará a que entiendas el "por qué" del flujo de trabajo que este plugin necesita para su correcto funcionamiento.

> [!IMPORTANT]
> _En esta documentación se asume que tienes conocimientos abundantes de Python, tanto para elementos programáticos como también, terminología técnica._

---

## 1. Archivo de control del juego.

> [!NOTE]
> - **Archivo de origen:** `<Tu repositorio>/game_status.json`
> - **Tipo de archivo:** Archivo de control JSON en repositorio de GitHub.

El archivo de control es simplemente un archivo JSON llamado `game_status.json` que se coloca en la ruta raíz del repositorio que has creado, y contiene los datos básicos para controlar el comportamiento de tu juego de manera remota. Este archivo debe verse así en las carpetas de tu repositorio:

<img width="80%" height="80%" alt="image" src="https://github.com/user-attachments/assets/693e9ba8-6638-46c6-98bc-01e2f72b01db" />

_Estructura de ejemplo del archivo de control JSON:_
```json
{
    "server" : {
        "version" : "1.0a",
        "online" : true,
        "restart_date" : "Sep 5, 2025 - 19:00 (UTC 0)"
    }
}
```
Las keys dentro del archivo de control esperan los siguientes datos:

- **`version` (str):**

  Esta key espera como valor, una string que contiene la versión de tu juego. Idealmente debe actualizarse cada vez que hagas una nueva versión del ejecutable del juego (debe ser exactamente la misma que colocas en la constante `config.version` del script `options.rpy`).

- **`online` (bool):**

  Esta key espera como valor un bool que indica si el juego debe estar en servicio o no. Si es `true`, entonces el juego funcionará para todos los jugadores. Si es `false`, entonces el juego asumirá que se está ejecutando labores de mantenimiento.

- **`restart_date` (str):**

  Si has establecido la key `"online"` en `false`, entonces esta key espera como valor una string que contenga la fecha y hora en que el periodo de mantenimiento finalizará. Tiene como objetivo ser mostrado al jugador en una ventana de notificación durante las labores de mantenimiento.

---

## 2. Constantes de ajustes.

> [!NOTE]
> - **Archivo de origen:** `/RenPyHub-Plugin/config.rpy`
> - **Tipo de archivo:** Script de configuraciones para el usuario final de Ren'PyHub.


El script `config.rpy` tiene como propósito configurar el entorno de trabajo de Ren'PyHub para tu juego, casi como si fuera rellenar un formulario. A continuación se indicará en detalle las constantes de configuración de este este script.

* **`IS_PUBLIC_REPO` (bool):**
  
  Esta constante le indica a los manipuladores de datos sobre el tipo de repositorio que quieres usar con Ren'PyHub. Establece esta constante como `True` si es un repositorio público, y `False` si es privado.

  _(Por defecto: `True`)_


* **`FINE_GRAINED_TOKEN` (NoneType/str):**

  Esta constante espera recibir una string con el Token de acceso (si es que creaste un _Fine-grained token_ en GitHub). Si has creado un Token, este debe tener los permisos <ins>limitados a solo lectura</ins> por seguridad, cuyo procedimiento de creación se indicará más adelante.

  Es de carácter obligatorio incluir un Token si usas un repositorio privado y estableces a `IS_PUBLIC_REPO` como `False`.

  _(Por defecto: `None`)_


* **`GITHUB_USERNAME` (str):**

  Esta constante espera recibir una string con el Username de tu cuenta de GitHub. Si no estás seguro de tu Username, puedes ir al inicio de tu repositorio y localizarlo en la URL de la misma, por ejemplo:
  
  ```
  https://github.com/CharlieFuu69/RenPyHub-Plugin
                    |------------|---------------|
                       Username        Repo
  ```

  _(Por defecto: `""`)_


* **`REPO_NAME` (str):**

  Esta constante espera recibir una string con el nombre de tu repositorio donde alojarás los recursos de tu juego. Si tampoco estás seguro, usa como referencia el ejemplo del **punto 1.3**.

  _(Por defecto: `""`)_


* **`RELEASE_TAG` (str):**

  Esta constante espera recibir una string con el Tag del release que contiene los recursos de tu juego. Al crear un release en tu repositorio, el tag estará visible junto a un símbolo de etiqueta:

  <img width="362" height="85" alt="image" src="https://github.com/user-attachments/assets/31b39740-5300-4cdc-8ab7-3c6dc8e7a990" />

  _(Por defecto: `""`)_


* **`GAME_WEBSITE_URL` (str)**

  Esta constante espera recibir una string con la URL que apunte hacia tu sitio web o perfil de tienda (como Steam o Itch). Esto tiene el objetivo de actuar como un hipervínculo que abra tu sitio web en el navegador de la computadora, para que el jugador descargue el nuevo ejecutable que has creado, en caso de que tu actualización implique hacer cambios en los "recursos esenciales" de tu juego.

  _(Por defecto: `""`)_

---

## 3. Manipuladores de datos.

> [!NOTE]
> - **Archivo de origen:** `/RenPyHub-Plugin/handlers.rpy`
> - **Tipo de archivo:** Script del Plugin de Ren'PyHub (evitar modificar este script).

El script `handlers.rpy` contiene el "núcleo" de Ren'PyHub, es decir, los elementos que controlan todo lo referente a las peticiones HTTP, la comprobación de actualizaciones y la descarga de datos. A continuación se indican las clases, métodos y funciones necesarias para trabajar con el plugin:

### 3.1. Clase `UpdateHandler(bufsize=1048576, http_timeout=10)`:

  Esta clase es un gestor completo para manipular las actualizaciones de paquetes en el juego, al utilizar GitHub como CDN para el juego.

  ---
  
  **PARÁMETROS OPCIONALES PARA INSTANCIAR:**

  - **`bufsize` (int):**
    Si quieres modificar el tamaño de búfer utilizado para el escaneo de paquetes locales, este debe ser un número entero indicando el tamaño en bytes, idealmente un múltiplo de 8.

    _(Por defecto: `1048576` bytes)_

  - **`http_timeout` (int):**
    
    Este valor corresponde al tiempo en segundos, antes de considerar una conexión como 'tiempo de respuesta agotado'.

    _(Por defecto: `10` segundos)_

  ---
  
  **ATRIBUTOS DE LA CLASE QUE CONTIENEN INFORMACIÓN ÚTIL:**

  - **`UpdateHandler.info` (dict):**

    Un diccionario que contiene los datos adquiridos desde el archivo de control `game_status.json` en tu repositorio.

  - **`UpdateHandler.resources` (list):**

    Una lista de diccionarios que contienen información de cada paquete que has alojado en GitHub. Estos diccionarios contienen lo siguiente:
    ```
    {
        "name" : "<Nombre y extensión del archivo>",
        "url" : "<Endpoint de descarga del archivo>",
        "hash" : "<Hash SHA-256 del archivo>",
        "size" : Tamaño del archivo en bytes
    }
    ```

  - **`UpdateHandler.downloads` (list):**

    Una lista de diccionarios de aquellos paquetes de recursos que necesiten ser actualizados o que estén pendientes de descargar. La estructura es similar al atributo `UpdateHandler.resources`.

  - **`UpdateHandler.download_size` (int):**
 
    Si hay paquetes pendientes de descargar, este atributo posee el tamaño total de descarga esperada en bytes.

  ---
  
  **ATRIBUTOS DE ESTADO DE PROCESO (BANDERINES):**

  - **`UpdateHandler.process_done` (bool):**

    Si la secuencia de búsqueda de actualizaciones está en curso, este atributo permanece en `False`. Cuando el proceso se completa u ocurre un error, el atributo cambia a `True`.

  - **`UpdateHandler.exc_output` (NoneType/str):**
 
    Si ocurrió un error durante el proceso de búsqueda de actualizaciones, como un fallo de conexión hacia GitHub o un error al procesar los paquetes, este atributo deja de ser `None` y captura el contenido de la excepción ocurrida (útil para mostrarla al jugador en una ventana de notificación).

  - **`UpdateHandler.exit` (NoneType/str):**

    Este atributo es un banderín que indica el estado final del proceso de búsqueda de actualizaciones, y estos estados son los siguientes:

    | Bandera      | Descripción del estado                                                                                                       |
    | ------------ | ---------------------------------------------------------------------------------------------------------------------------- |
    | `None`       | No hay actualizaciones pendientes ni ningún otro evento en particular que requiera de atención (el juego inicia normalmente) |
    | `"offline"`  | Hay labores de mantenimiento en curso (el juego debería ser inaccesible en esta situación)                                   |
    | `"update"`   | La versión del juego no es la misma que la del archivo de control (hay una actualización del ejecutable que es necesaria)    |
    | `"download"` | Se encontraron paquetes que deben actualizarse o pendientes de descargar (muestra una confirmación de descarga)              |

  ---

  **MÉTODOS DE LA CLASE PARA UTILIZAR:**

  - **`UpdateHandler.start()`:**
    
    Este método ejecuta todo el flujo de trabajo interno para la búsqueda de actualizaciones. Al llamar, es necesario ejecutar dentro de un hilo utilizando `renpy.invoke_in_thread()`, pues si no se ejecuta en un hilo separado del juego, el juego podría "congelarse" durante el procedimiento.

---

### 3.2. Clase `DownloadHandler(packages, **kwargs)`:

  Esta clase se encarga de gestionar el procedimiento de descarga de datos del juego. Utiliza los datos recopilados por la clase `UpdateHandler()` para descargar una cola de paquetes, y la lógica de descarga es a prueba de interrupciones. Toda descarga interrumpida de un paquete por fallos de conexión u otros, se reanudará desde el byte en el que ocurrió la falla.

  ---
  
  **PARÁMETROS OBLIGATORIOS AL INSTANCIAR:**

  - **`packages` (list):**

    Este parámetro espera recibir una lista que contiene diccionarios con los datos de los paquetes a descargar. Para este efecto, en la mayoría de casos se esperan los datos que se almacenaron en el atributo `downloads` de la instancia de `UpdateManager()`.

  ---

  **PARÁMETROS DE PALABRA CLAVE (OPCIONALES):**

  - **`rootdir` (str):**

    Si no es `config.gamedir` (la ruta que apunta hacia la carpeta `/game` de tu juego), entonces debe ser una string con la ruta del disco donde deberían descargarse todos los paquetes.

    _(Por defecto: `config.gamedir`)_

  - **`bufsize` (int):**
 
    Un número entero que representa el tamaño del búfer de descarga de datos, en bytes. Idealmente, se recomienda un tamaño de búfer que sea un múltiplo de 8.

    _(Por defecto: `1024` bytes)_

  - **`http_timeout` (int):**
    
    Este valor corresponde al tiempo en segundos, antes de considerar una conexión como 'tiempo de respuesta agotado'.

    _(Por defecto: `10` segundos)_

  ---

  **ATRIBUTOS DE ESTADO DE PROCESO (BANDERINES):**

  - **`DownloadHandler.process_done` (bool):**

    Si el proceso de descarga de datos está en curso, este atributo permanece en `False`. Cuando el proceso se completa u ocurre un error, el atributo cambia a `True`.

  - **`DownloadHandler.exc_output` (NoneType/str):**
 
    Si ocurrió un error durante el proceso de descarga de datos, como un fallo de conexión hacia GitHub, este atributo deja de ser `None` y captura el contenido de la excepción ocurrida (útil para mostrarla al jugador en una ventana de notificación).

  ---

  **MÉTODOS DE LA CLASE PARA UTILIZAR:**

  - **`DownloadHandler.start()`:**

    Este método ejecuta todo el flujo de trabajo interno para la descarga de datos. Al llamar, es necesario ejecutar dentro de un hilo utilizando `renpy.invoke_in_thread()`, pues si no se ejecuta en un hilo separado del juego, el juego podría "congelarse" durante la descarga.

  - **`DownloadHandler.fmt_callback()`:**
 
    Este método se encarga de retornar una string con el progreso de descarga legible para humanos, con el progreso total (en MB), la velocidad de descarga (MB/s), el progreso de bloques descargados y el progreso total como porcentaje. Es útil para mostrar el progreso en pantalla de esta manera:

    <img width="60%" height="60%" alt="image" src="https://github.com/user-attachments/assets/aa27962a-ef64-462c-ba59-7d1fddbe9ffc" />

    _(Debe ser llamado en una screen que se actualiza constantemente, tal como se aprecia en el código del proyecto de muestra.)_

---

## 4. Funciones utilitarias.

> [!NOTE]
> - **Archivo de origen:** `/RenPyHub-Plugin/handlers.rpy`
> - **Tipo de archivo:** Script del Plugin de Ren'PyHub (evitar modificar este script).

El script `handlers.rpy`, además de tener los manipuladores de datos, posee unas funciones adicionales que son utilizadas en el flujo de trabajo interno de Ren'PyHub, pero que de igual manera los puedes utilizar en alguna cosa diferente de lo que involucra al plugin. En resumen, los puedes usar para otra cosa que necesites en tu juego. Vamos allá!

### 4.1. Función `sha256sum(fn, bufsize)`:

  Esta es una función utilitaria que es empleada por Ren'PyHub dentro de su flujo de trabajo para digerir un archivo y obtener su Hash SHA-256.

  **PARÁMETROS OBLIGATORIOS:**

  - **`fn` (str):**
 
    Una string con la ruta en el disco del archivo que quieres digerir.

  - **`bufsize` (int):**
 
    Un entero que indica el tamaño máximo de cada fragmento a analizar. Idealmente debe ser un múltiplo de 8 (Ejemplo: 1024, 4096, etc.)

---

### 4.2. Función `datasize(length)`:

  Esta función se encarga de convertir un número entero que representa una longitud de bytes, y retorna una string con la cantidad convertida en kB, MB o GB.

  **PARÁMETROS OBLIGATORIOS:**

  - **`length` (int):**

    Un entero que representa una longitud de datos, en bytes.

---

<h4 align = "center"> ¿Donde quieres ir ahora? </h4>
<h5 align = "center">
    <a href="https://github.com/CharlieFuu69/RenPyHub-Plugin/wiki/advices%E2%80%90esp"> Indicaciones y consideraciones </a> | 
    <a href="https://github.com/CharlieFuu69/RenPyHub-Plugin/wiki/tutorial%E2%80%90esp"> Tutorial de implementación </a>
</h5>