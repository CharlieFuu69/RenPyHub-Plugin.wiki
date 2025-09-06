<p align="center">
  <img width="100%" height="100%" alt="renpyhub-banner" src="https://github.com/user-attachments/assets/c69c9d56-8cf5-4e39-bc3f-170b5f116c94" />
</p>

<h2 align = "center"> Tutorial de implementación </h3>

En esta sección haremos que la documentación tome sentido, y que todo lo que compone a Ren'PyHub sea implementado en un caso de uso real. Partiremos por los datos que debes reunir, previo a implementar el gestor de recursos en tu juego, y luego, iremos de lleno a la integración del plugin en tu juego.

---

## 1. Preparar a GitHub para tu juego.

En este ítem trataremos los pasos a seguir para comenzar a trabajar con la infraestructura de GitHub para tu juego. En principio, tendrás que crear una cuenta en GitHub para crear repositorios y trabajar con ellos, necesario para el propósito lógico de Ren'PyHub. Si ya te has creado una cuenta, entonces continúa leyendo.

### 1.1. Crear un repositorio de GitHub.

Para alojar los paquetes de recursos de tu juego en GitHub, necesitamos de algo llamado "repositorio", y en este sub-ítem te indicaré como crearlo. Vamos a ver cómo se hace:

* **Paso 1: Localizar la página principal de tu cuenta, y crear un repositorio.**

  <img width="713" height="410" alt="image" src="https://github.com/user-attachments/assets/d4a0d29f-2410-4e08-8292-1a932d70abda" />

  En la esquina superior izquierda de la pantalla hay un botón verde que tiene un ícono de libro. Presiónalo para que se abra una página con el panel de creación de repositorios.

---

* **Paso 2: Dar un nombre al repositorio.**

  <img width="70%" height="70%" alt="image" src="https://github.com/user-attachments/assets/57835684-7665-4a4a-8ea8-89c65d34837e" />

  Lo primero que se te pedirá es darle un nombre a tu repositorio (este es muy importante), y de manera opcional puedes agregar una descripción, el cual no es precisamente relevante para el funcionamiento de Ren'PyHub. El nombre es muy importante porque es un dato que se requerirá más adelante.

---

* **Paso 3: Configurar el repositorio a crear.**

  <img width="70%" height="70%" alt="image" src="https://github.com/user-attachments/assets/809bb919-8f22-4be1-89f8-cdfaf2bc3ae6" />

  En este punto se te pedirá configurar la visibilidad del repositorio (rectángulo rojo). Si quieres que tu proyecto y tus assets sean públicos, entonces en la opción **"Choose visibility"**, elige la opción **"Public"**. En el caso contrario de que no quieras exponer tus paquetes de recursos al público, entonces elige la opción **"Private"**.

> [!IMPORTANT]
> Si tu proyecto está en visibilidad pública, recomendaría que agregaras un archivo de licencia al proyecto (encerrado en púrpura). Para más información acerca de las licencias en GitHub, visita la sección **[Licenciando un repositorio](https://docs.github.com/es/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/licensing-a-repository)** de la documentación de GitHub.
  
Para el caso de este tutorial, elegiremos hacer un repositorio privado. Para que te aparezca la vista de código de inmediato, activa la opción **"Add README"** (rectángulo verde lima), que creará un archivo `README.md` en la raíz de tu repositorio, el cual puedes usar como página principal.

Por último, presiona **"Create repository"**, y ya estará listo tu nuevo repositorio. Cuando se haya creado tu repositorio, siguiendo las instrucciones de arriba, se verá algo así:

<img width="70%" height="70%" alt="image" src="https://github.com/user-attachments/assets/aa684caf-c57d-4e41-8b99-a4745499fd1b" />

En este tutorial nuestro repositorio hipotético se llamará **`cool-first-repo`**, cuyo nombre debemos tener en cuenta debido a que es un dato requerido.

---

### 1.2. Creando el archivo de control `game_status.json`.

En este punto seguiremos con crear el archivo de control, el cual tiene como propósito manejar el comportamiento del juego para los jugadores. Veamos el paso a paso.

* **Paso 1: Crear un nuevo archivo en los directorios del repositorio.**

  <img width="70%" height="70%" alt="image" src="https://github.com/user-attachments/assets/bed9a9b0-4c67-4f8b-b9a9-942ded02cea4" />

  En la página de inicio de tu repositorio, encima de la vista de archivos verás un botón que dice **"Add file"**. Al presionarlo se desplegará un menú contextual en el que presionarás **"Create new file"** (rectángulo púrpura).

---

* **Paso 2: Renombrar archivo y escribir el contenido.**

  <img width="70%" height="70%" alt="image" src="https://github.com/user-attachments/assets/0fb76409-1cc4-4f79-88ff-fe3f41e9cf2a" />

  Cuando se abra la vista de edición de archivo, lo primero será escribir el nombre del archivo. En el campo superior (rectángulo verde lima) debes escribir como nombre `game_status.json`. Luego, como contenido del archivo escribes el fragmento visible en el screenshot, cuya estructura fue explicada en detalle en la sección **[Archivo de control del juego](https://github.com/CharlieFuu69/RenPyHub-Plugin/wiki/documentation%E2%80%90esp#1-archivo-de-control-del-juego)** de la documentación de Ren'PyHub. En este caso de ejemplo, la versión de nuestro juego es `1.0`, y su estado Online es `true` (está en operación).

> [!NOTE]
> El repositorio de este plugin contiene el mismo archivo en la ruta raíz de la vista de archivos. Puedes usarla como plantilla y modificarla según los requerimientos de tu juego.

---

* **Paso 3: Confirmar la creación del archivo.**

  <img width="70%" height="70%" alt="image" src="https://github.com/user-attachments/assets/dabeafdd-465b-47d1-a657-c44bfc7cb41b" />

  Para confirmar la creación del archivo de control, presiona el botón **"Commit changes..."**. Aparecerá una ventana emergente para que escribas los detalles de tu confirmación (opcional). Presiona nuevamente **"Commit changes"** y el archivo de control estará creado en la ruta raíz de tu repositorio.

Cuando el archivo de control se haya confirmado, será visible en la vista de archivos de tu repositorio:

<img width="70%" height="70%" alt="image" src="https://github.com/user-attachments/assets/e253a77e-e24c-4c87-a439-034f81ffd1ee" />

---

### 1.3. Cargando los recursos de tu juego en un Release.

Ahora llegó el momento en que aprenderás a crear un Release para cargar tus recursos. Por qué un release y no los directorios de tu repositorio? Pues simple: un release tiene mayor capacidad de almacenamiento que el repositorio en sí mismo. En una cuenta gratuita, cada archivo subido a los directorios de un repositorio no pueden exceder los 25 MB si subes archivos desde el navegador (**[ver documentación de GitHub](https://docs.github.com/es/repositories/working-with-files/managing-large-files/about-large-files-on-github)**). En este caso, la mejor opción para el propósito serán los Releases. Veamos como crear uno y subir archivos.

* **Paso 1: Localizar la sección para crear Releases.**
  
  <img width="70%" height="70%" alt="image" src="https://github.com/user-attachments/assets/33ee694c-c740-4a5b-9a08-5a877e2b9511" />

  En la página de inicio de tu repositorio, en el área derecha de la pantalla verás un apartado **"Releases"**. Presiona donde dice **"Create a new release"** y se abrirá el panel de creación de releases.

---

* **Paso 2: Configurar el Tag del release.**

  <img width="70%" height="70%" alt="image" src="https://github.com/user-attachments/assets/64f9526d-a88a-4d65-9319-7647a0dac75e" />

  El tag del release es muy importante, ya que también es un dato requerido por el plugin al momento de funcionar. Para crearlo, debes presionar el botón **"Tag"** (rectángulo verde lima), y en el campo de entrada escribes el tag que le quieras dar. En el caso del tutorial, consideraremos a `cdn-test` como el Tag de este release.

  Por último presiona **"Create new tag"** (rectángulo púrpura), y ya tenemos el tag creado para el Release.

---

* **Paso 3: Subir los paquetes de recursos al release.**

  <img width="70%" height="70%" alt="image" src="https://github.com/user-attachments/assets/bf26c88d-13ea-42da-b7e4-859ed485fc1c" />

  Si haces scroll hacia abajo, verás que hay una caja que dice **"Attach binaries by dropping them here or selecting them"**. Busca los paquetes en tu computadora, selecciónalos y luego arrastra hasta esa caja. Ahí comenzará la subida de los archivos y se irán listando como aparece en el screenshot. Cuando los paquetes se hayan subido por completo, presiona **"Publish release"**.

Cuando el release haya sido creado, se verá así:

<img width="70%" height="70%" alt="image" src="https://github.com/user-attachments/assets/f42da5a0-7bfe-4f87-a99c-2119c88e9108" />

Los paquetes RPA adjuntados en el release se listan en la parte inferior (rectángulo verde lima). Para Ren'PyHub, estos son los archivos que automáticamente listará para considerarlos en la descarga o en actualizaciones.

> [!IMPORTANT]
> El Tag del release (rectángulo púrpura) es requerido para configurar Ren'PyHub en tu juego.

---

### 1.4. ¿Cómo obtener un Token de Acceso?

> [!IMPORTANT]
> La adquisición de un Token es de carácter obligatorio para quienes hagan repositorios privados. Los repositorios privados requieren de una autenticación por Token para permitir el acceso a sus archivos, caso contrario con los repositorios públicos donde el contenido si es accesible de manera libre.

Los Tokens de acceso son un método de autenticación para realizar consultas a los datos de un repositorio por medio de la API de GitHub, en casos donde estemos trabajando con repositorios privados, o bien, si es que queremos tener una ventana más grande de peticiones permitidas por la API. Para aprender a crear Tokens de acceso, continúa leyendo.

* **Paso 1: Localizar la página de inicio de tu cuenta.**
  
  <img width="70%" height="70%" alt="image" src="https://github.com/user-attachments/assets/63904a10-f3dd-4f51-914c-d253292aa098" />

  En la página de inicio de tu cuenta, localiza el ícono de tu perfil en el área superior derecha de la pantalla. Presiónalo y baja hasta la opción **"Settings"**.

---

* **Paso 2: Ir a los ajustes de desarrollador.**

  <img width="70%" height="70%" alt="image" src="https://github.com/user-attachments/assets/d297169c-ab5c-4d04-8762-83d1affa9d6d" />

  Al abrir el panel de configuración de cuentas, pon atención al menú del costado izquierdo. Haz scroll hacia abajo hasta que encuentres el botón **"Developer settings"**. Haz click en ese botón para acceder a los ajustes de desarrollador.

---

* **Paso 3: Abrir el panel de creación de Tokens.**

  <img width="70%" height="70%" alt="image" src="https://github.com/user-attachments/assets/f37bb883-9c49-4691-9f3a-793688634ad3" />

  Cuando abras los ajustes de desarrollador verás ese menú pequeño. Presiona la pestaña **"Personal access tokens"**, y luego selecciona la opción **"Fine-grained tokens"** (es el más recomendado para este caso). Cuando se despliegue la vista de tokens creados, debes crear uno presionando **"Generate new token"**.

---

* **Paso 4: Configurar los aspectos básicos del Token.**

  <img width="70%" height="70%" alt="image" src="https://github.com/user-attachments/assets/7afba9be-64e0-4f41-81d0-b0e0e23dff8b" />

  Lo primero que se te pedirá será agregarle un nombre a tu Token (rectángulo verde lima), que tiene una mera finalidad de mantener organizados tus tokens creados en tu cuenta de GitHub. Luego debes ajustar la fecha de expiración del token (rectángulo púrpura), es decir, la validez del token de acceso que vayas a configurar. Recomiendo ajustar la fecha de expiración (opción **"Custom"**) en un periodo de 1 año, pues es buena práctica que el token se vaya renovando cada ciertos tramos de tiempo.

---

* **Paso 5: Asignar acceso a un solo repositorio en específico.**

  <img width="70%" height="70%" alt="image" src="https://github.com/user-attachments/assets/05a62b7a-3107-4ff9-af7b-4ddb4dbe3721" />

  Esta sin duda es la mejor práctica, sobre todo si tu cuenta tiene varios repositorios. Un poco más abajo de configurar la expiración del token, te encontrarás con la configuración de acceso de repositorios. Selecciona la opción **"Only select repositories"** (rectángulo verde lima), y selecciona el repositorio donde tienes alojados los paquetes de recursos de tu juego. En el caso del tutorial, estamos trabajando con un repositorio llamado **`cool-first-repo`** (rectángulo púrpura).

---

* **Paso 6: Configurar los permisos de acceso del token.**

  <img width="70%" height="70%" alt="image" src="https://github.com/user-attachments/assets/3fc4f92e-a7e8-4156-96fc-006425b27bbb" />

  Si haces scroll hacia abajo, te encontrarás con el área para ajustar los permisos que tendrá el token sobre tu repositorio. Esto es muy importante ya que esto define las acciones que se pueden hacer a través de la API de GitHub con tu repositorio. Para agregar permisos, presiona el botón **"Add permissions"** (rectángulo verde lima), y busca el permiso **"Contents"**. Se te agregará este permiso seguido de **"Metadata"** (que es requerido por el permiso "Contents"). Luego, asegúrate que el acceso sea de solo lectura seleccionando siempre **"Read-only"** (rectángulos púrpura).

  Por último presiona el boton **"Generate token"**, en el área inferior de la pantalla. Aparecerá una ventana emergente para confirmar los permisos añadidos, donde debes volver a presionar **"Generate token"**.

---

* **Paso 7: Guardar el token creado.**

  <img width="70%" height="70%" alt="image" src="https://github.com/user-attachments/assets/f3112958-996d-43c1-a112-cf5ed626a933"/>

  Cuando hayas creado el token, en tu lista de tokens creados aparecerá el token para que lo copies y lo guardes en alguna parte. Tal como advierte GitHub, cópialo porque luego no podrás verlo nuevamente.

  Al igual que el Username de tu cuenta, el nombre del repositorio, y el Tag del release de tus recursos, el token de acceso es un dato que se requerirá en la implementación del plugin en tu juego, si es que hiciste un repositorio privado. 

---

## 2. Implementación de Ren'PyHub en tu juego.

En este ítem trataremos la parte de integrar Ren'PyHub en tu juego, pues a este punto ya terminamos de preparar el lado de GitHub, y ahora solo queda implementar el sistema del lado del juego. Aquí veremos cómo utilizar de manera apropiada los elementos que pone a disposición Ren'PyHub para el usuario final.

### 2.1. ¿Cómo instalar el plugin?

Para que el juego pueda comenzar a trabajar con Ren'PyHub, debes descargar el plugin desde el **[Release más reciente](https://github.com/CharlieFuu69/RenPyHub-Plugin/releases)** en este repositorio. Para instalarlo, solo necesitas descargar el archivo `Ren'PyHub-Plugin.zip` y descomprimir su contenido dentro de la carpeta `/game` de tu juego. El procedimiento es sumamente sencillo:

<img width="70%" height="70%" alt="image" src="https://github.com/user-attachments/assets/39156cbe-9c53-43f6-a45b-ad9fe788c37f" />

El contenido del archivo ZIP es el siguiente:
```
/RenPyHub-Plugin.zip
|    /RenPyHub-Plugin
|    |    /config.rpy
|    |    /handlers.rpy
|    |    /screens.rpy
|    |    /workflow.rpy
|    |    /ui_frame_notify.png
```
Las screens en la ruta `/RenPyHub-Plugin/screens.rpy` ya vienen prefabricadas para que su integración en tu juego sea lo mas inmediata posible. De manera adicional si tienes conocimientos en Lenguaje de Screens, puedes personalizarlas en caso de que el diseño no sea de tu agrado.

> [!IMPORTANT]
> Puedes personalizar las screens de la manera que tú quieras, siempre y cuando dejes intacto el flujo de trabajo, como condicionales, acciones y llamadas a funciones.

---

### 2.2 Configurando Ren'PyHub.

Ahora llegó el momento donde necesitaremos algunos datos importantes que fueron señalados en este tutorial. Estos datos importantes son los siguientes:

* Tu Username de GitHub.
* El nombre de tu repositorio.
* El Tag del release que contiene los paquetes de recursos de tu juego.
* El Token de acceso (si es que has creado un repositorio privado).

En el ítem 1 de este tutorial, y en la sección **[Constantes de ajustes](https://github.com/CharlieFuu69/RenPyHub-Plugin/wiki/documentation%E2%80%90esp#2-constantes-de-ajustes)** de la documentación, se in<dican como obtener estos datos. Sin más que decir, hora de abrir el editor de código:

* **Paso 1: Localizar y editar el script `/RenPyHub-Plugin/config.rpy`.**

  El script `config.rpy` tiene como finalidad configurar el comportamiento del plugin, solicitando los datos necesarios para construir los endpoints internamente. Comprendiendo lo visto en la sección **[Constantes de ajustes](https://github.com/CharlieFuu69/RenPyHub-Plugin/wiki/documentation%E2%80%90esp#2-constantes-de-ajustes)** de la documentación, y considerando que nuestro repositorio hipotético del tutorial fue creado como privado, entonces nuestras constantes en este script quedarían como:
  
  ```renpy
  ## ¿El repositorio es público?
  define IS_PUBLIC_REPO = False

  ## Token con permisos de SOLO LECTURA (Obligatorio si el repositorio es privado)
  define FINE_GRAINED_TOKEN = "github_pat_XXXXXXXXXXXXXXXXXXXXXX_YYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYY"
                                                                 
  ## Datos requeridos en los Endpoints
  define GITHUB_USERNAME = "CharlieFuu69"
  define REPO_NAME = "cool-first-repo"
  define RELEASE_TAG = "cdn-test"

  ## URL de la web donde se puede descargar el ejecutable de tu juego
  define GAME_WEBSITE_URL = "https://github.com/CharlieFuu69/RenPyHub-Plugin"
  ```
  En resumen:

  - **`IS_PUBLIC_REPO`:** Queda establecida como `False`.
  - **`FINE_GRAINED_TOKEN`:** Toma el token de acceso que creamos en el **ítem 1.4** de este tutorial.
  - **`GITHUB_USERNAME`:** Toma el Username `"CharlieFuu69"` (creador del repositorio de prueba).
  - **`REPO_NAME`:** Toma el nombre `"cool-first-repo"` (el nombre del repositorio de este tutorial).
  - **`RELEASE_TAG`:** Toma el tag `"cdn-test"` (el Tag del release que hicimos en este tutorial).
  - **`GAME_WEBSITE_URL`:** Toma la URL del repositorio (puede ser la URL del sitio web de tu juego).
 
---

* **Paso 2: Agregar el flujo de trabajo en el `label splashscreen`.**

  En la secuencia de arranque, el `label splashscreen` es el primero en ejecutarse cuando se renderiza la pantalla de juego, y es utilizada generalmente para mostrar una pantalla de bienvenida al jugador, antes de lanzar el menú principal del juego. Resulta que en este label es donde ocurrirá la fase de comprobación de actualizaciones y descarga de datos.

  Imaginemos un caso hipotético donde tenemos el `label splashscreen` en `script.rpy`. Dentro de este label, debemos anteponer ante cualquier cosa, un llamado al label `seq_check_updates`, tal como se aprecia a continuación:

  ```renpy
  label splashscreen:

    ## Llama al label con el flujo de trabajo de Ren'PyHub
    call seq_check_updates

    ## Si el label retorna, aquí van tus pantallas de bienvenida al juego,
    ## ejecutándose normalmente si no se encuentran actualizaciones.

    return
  ```
  Probablemente te estés preguntando de donde salió ese label llamado `seq_check_updates`. Este label está dentro del script `RenPyHub-Plugin/workflow.rpy`, que contiene todo el flujo de trabajo estándar del plugin. El código del script `workflow.rpy` se ve así:
  ```renpy
  ## -------------------------------------------------------------------------- ##
  ## Flujo de trabajo de Ren'PyHub

  ## Comprobación de actualizaciones
  label seq_check_updates:
  
      ## Instancia a la clase UpdateHandler()
      $ cdn = UpdateHandler()

      call screen check_updates

      ## ¿El ejecutable necesita actualizarse?
      if cdn.exit == "update":
          call screen msg_global_update

      ## ¿Hay una fase de mantenimiento? (Opcional)
      elif cdn.exit == "offline":
          call screen msg_maintenance_notice

      ## ¿Hay archivos pendientes de actualizar o descargar?
      elif cdn.exit == "download":
          call screen msg_dl_confirmation

          ## Instancia la clase DownloadHandler() para realizar la descarga
          $ download = DownloadHandler(
              packages=cdn.downloads,  ## La lista de paquetes pendientes de descargar
              rootdir=config.gamedir,  ## Aapunta a la carpeta /game
              bufsize=25600            ## Búfer: 25 kiB
          )

          ## Salta a la secuencia de descargas
          jump seq_download
  
  
      ## Si no se encuentran actualizaciones, retorna al flujo del `label splashscreen`
      else:
          return
  
  
  ## Secuencia de descarga de assets
  label seq_download:
      call screen download_assets
      call screen msg_dl_complete
  
      ## Cierra el juego y lo ejecuta de nuevo
      $ renpy.quit(save=False, relaunch=True)
  ```

  Si agregas la llamada `call seq_check_updates` justo al empezar el `label splashscreen`... listo. Ya tienes implementado por completo a Ren'PyHub en tu juego.

---

* **Paso 3: Ejecución.**

  Este sin lugar a dudas es el momento de mayor nerviosismo, porque no sabemos si funcionará o no. Con todo lo que realizamos anteriormente, el juego ya está listo para ejecutar, y este sería el comportamiento esperado:

  https://github.com/user-attachments/assets/808783df-b032-40b5-ad25-2f353dbcaecd

  Si has seguido los pasos tal como se indicó en este tutorial, ¡ya estás usando Ren'PyHub en toda su extensión!

---

<h4 align = "center"> ¿Donde quieres ir ahora? </h4>
<h5 align = "center">
    <a href="https://github.com/CharlieFuu69/RenPyHub-Plugin/wiki/documentation%E2%80%90esp"> Documentación de Ren'PyHub </a> | 
    <a href="https://github.com/CharlieFuu69/RenPyHub-Plugin"> Inicio del repositorio </a>
</h5>