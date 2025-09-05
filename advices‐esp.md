<p align="center">
  <img width="100%" height="100%" alt="renpyhub-banner" src="https://github.com/user-attachments/assets/c69c9d56-8cf5-4e39-bc3f-170b5f116c94" />
</p>

<h2 align = "center"> Indicaciones y consideraciones </h2>

En esta sección verás todo lo que necesitas saber antes de implementar Ren'PyHub por completo en tu juego, pues el juego debe ser preparado para que funcione con una lógica o flujo de trabajo en específico, si es que pretendes utilizar este plugin para gestionar tus recursos (paquetes RPA). Quédate para conocer más información que deberías tener en cuenta antes de utilizar Ren'PyHub.

---

## 1. ¿Cómo deberías organizar tu juego?

Primero, debes considerar que el juego internamente debe ser seccionado de tal manera que haya "recursos esenciales" y "recursos secundarios", haciendo alusión a que habrán assets que si o si deberán ser distribuidos con el ejecutable, mientras que los demás paquetes RPA serán descargados In-Game al ejecutar el juego. Vamos a ver una explicación más profunda.

* **1.1. ASSETS ESENCIALES:**
  Se debe considerar como "assets/recursos esenciales" a todo aquel recurso o código incluido en un paquete RPA <ins>que sea indispensable para que el juego se ejecute en su estado más básico</ins> sin ningún tipo de problema. En síntesis, son todos los recursos que deberían estar desde siempre en el paquete ZIP de tu compilación, y no en los paquetes paquetes RPA a subir en el repositorio. Un ejemplo de ello serían los siguientes elementos:

  * **Las carpetas `/lib` y `/renpy`:** Contienen los recursos del motor de Ren'Py para ejecutar tu juego.
  * **El script `options.rpy`:** Contiene los ajustes de compilación y otros detalles básicos de tu juego.
  * **El script `gui.rpy`:** Contiene los ajustes de UI generados por Ren'Py para tu proyecto.
  * **El script `screens.rpy`:** Contiene las screens generadas por Ren'Py para tu proyecto. Si hiciste screens para usarlos dentro de la historia (posterior a `label start`), aconsejaría colocarlas en un script por separado.
  * **El `label start`:** Si no existe el label start para antes de que se renderice la pantalla de juego, Ren'Py se romperá con una excepción `could not find label start`. Podrías dejar al `label start` para que salte hacia un label con tu historia usando `jump`, por ejemplo:

    *Ejemplo de `script.rpy` (como un recurso esencial):*
    ```renpy
    ## Aquí comienza tu juego
    label start:

        ## El label `chapter_01` debería estar en algún script de los paquetes RPA
        ## subidos a tu repositorio.
        jump chapter_01
    ```

    *Ejemplo de `story_chapter_01.rpy` (como un script dentro de un RPA alojado en GitHub):*
    ```renpy
    ## En este script y label empieza la historia
    label chapter_01:

        ## Aquí escribes los diálogos
    ```

    *Árbol de carpetas que deberían ser incluidos como recursos esenciales en el paquete ZIP de tu juego:*
    ```
    /<GameName>
    |    /game
    |    |    /gui
    |    |    /tl
    |    |    /audio
    |    |    |    /main (*)
    |    |
    |    |    /images
    |    |    |    /main (*)
    |    |
    |    |    /RenPyHub-Plugin (*)
    |
    |    /lib
    |    /renpy
    |    /renpy.exe
    |    /renpy.py
    |    /renpy.sh
    ```
    
> [!NOTE]
> - _`/main` es una carpeta hipotética donde podrías incluir archivos que pretendas usar en el flujo de juego, antes de que los paquetes RPA alojados en GitHub sean descargados._
> - _La carpeta `/RenPyHub-Plugin` contiene el gestor de assets, por ende necesita ser considerado como un "recurso esencial"._
>
> Podrías agrupar todos los assets esenciales de la carpeta `/game` en un paquete RPA e incluirlo en el archivo ZIP de tu juego.
 

* **1.2. ASSETS SECUNDARIOS:**

  Se debe considerar como "assets/recursos secundarios" a todos aquellos recursos que <ins>no son esenciales para que el juego se ejecute en su estado más básico</ins>, es decir, los recursos que incluirás en los paquetes RPA que pretendes alojar en GitHub y que serán descargados posteriormente por el juego. Estos recursos pueden ser generalmente archivos que uses <ins>dentro de la historia de tu juego</ins>, como por ejemplo:

  - Archivos de audio (BGMs, SFX, Sonidos de interfaz en la historia).
  - Archivos de video.
  - Imágenes (BGs, CGs o diseños de UI presentes dentro de la historia).
  - Scripts con los capítulos de la historia (diálogos y escenas).
  - Scripts con diseños de UI (screens) que mostrarás en la historia.
  - Scripts con definiciones que usarás posterior a comenzar una partida.
 
  *Ejemplo de árbol de carpetas con el contenido que podrías catalogar como "recursos secundarios":*
  
  ```
  /<GameName>
  |    /game
  |    |    /audio
  |    |    |    /streamed (*)
  |    |
  |    |    /images
  |    |    |    /streamed (*)
  |    |
  |    |    /streamed_scripts
  ```

> [!NOTE]
> - _`/streamed` es una carpeta hipotética donde podrías incluir archivos que podrían formar parte de los paquetes RPA que pretendes alojar en GitHub._
> - _`/streamed_script` es una carpeta hipotética donde podrías incluir los scripts que pretendes usar posterior a la descarga de recursos, formando parte de los paquetes RPA que pretendes alojar en GitHub._
>
> Lógicamente estos paquetes no deberían ser incluidos en el archivo ZIP de tu juego, pues el juego las descargará al ser ejecutado.

---

## 2. Límites de la API de GitHub.

Aquí debemos tomar consideración de que, si bien podemos usar GitHub como CDN para nuestros juegos, las consultas a la API y las consultas en general a los servicios de GitHub poseen ciertos límites, tanto para usuarios gratuitos como usuarios de categoría Enterprise. En la práctica (incluso si eres un usuario gratuito), si almacenas pocos paquetes de recursos en GitHub el impacto en las peticiones hacia la API van a ser imperceptibles, puesto que de base Ren'PyHub solo realiza un total de 2 peticiones a la API (sumado a la cantidad de paquetes que hayas subido).

De igual manera, pongo a disposición de todos la información de las limitantes de la API de GitHub.

---

### 2.1. Peticiones no autenticadas.

> [!IMPORTANT]
> Referencia de documentación de GitHub: **[Límite primario para usuarios no autenticados](https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api?apiVersion=2022-11-28#primary-rate-limit-for-unauthenticated-users)**.

Si eres un usuario haciendo peticiones no autenticadas (es decir, que utilizan la API sin un token de acceso), estás limitado a adquirir información que únicamente sea pública. Para acceder a repositorios privados, es de carácter mandatorio contar con un token de acceso para autenticar.

Todos aquellos usuarios no autenticados, están limitados a realizar un máximo de **60 peticiones por hora**, considerando la dirección IP desde donde provino la petición.

---

### 2.2. Peticiones autenticadas.

> [!IMPORTANT]
> Referencia de documentación de GitHub: **[Límite primario para usuarios autenticados](https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api?apiVersion=2022-11-28#primary-rate-limit-for-authenticated-users)**.

Se considera como "peticiones autenticadas" a la API de GitHub, todas aquellas que sean efectuadas con una autenticación por token de acceso. En el caso de una petición con token de acceso, cada token posee una limitación de **5000 peticiones por hora** para usuarios gratuitos, y un límite de **15000 peticiones por hora** para usuarios Enterprise.

---

### 2.3. Limitaciones secundarias.

> [!IMPORTANT]
> Referencia de documentación de GitHub: **[Límites secundarios](https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api?apiVersion=2022-11-28#about-secondary-rate-limits)**.

Hay algunos límites secundarios que GitHub posee en su API, con la finalidad de mitigar ataques DDoS o similares. Entre la lista de limitaciones secundarias que le importan a Ren'PyHub, son las siguientes:

* **Peticiones simultáneas:**

  Se admite un máximo de 100 peticiones simultáneas a la API.

* **Peticiones por minuto a un solo endpoint:**

  No puedes hacer más de 900 peticiones en 1 minuto a un único endpoint de la API.



---

<h4 align = "center"> ¿Donde quieres ir ahora? </h4>
<h5 align = "center">
    <a href="https://github.com/CharlieFuu69/RenPyHub-Plugin/wiki/quickstart%E2%80%90esp"> Inicio rápido </a> | 
    <a href="https://github.com/CharlieFuu69/RenPyHub-Plugin/wiki/documentation%E2%80%90esp"> Documentación de Ren'PyHub </a>
</h5>