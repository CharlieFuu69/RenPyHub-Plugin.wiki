<p align="center">
  <img width="100%" height="100%" alt="renpyhub-banner" src="https://github.com/user-attachments/assets/c69c9d56-8cf5-4e39-bc3f-170b5f116c94" />
</p>

<h3 align = "center"> Indicaciones y recomendaciones </h3>

En esta sección verás todo lo que necesitas saber antes de implementar Ren'PyHub por completo en tu juego, pues el juego debe ser preparado para que funcione con una lógica o flujo de trabajo en específico, si es que pretendes utilizar este plugin para gestionar tus recursos (paquetes RPA). Quédate para conocer más información que deberías tener en cuenta antes de utilizar Ren'PyHub.

---

### 1. ¿Cómo deberías organizar tu juego?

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

<h4 align = "center"> ¿Donde quieres ir ahora? </h4>
<h5 align = "center">
    <a href="https://github.com/CharlieFuu69/RenPyHub-Plugin/wiki/quickstart%E2%80%90esp"> Inicio rápido </a> | 
    <a href="https://github.com/CharlieFuu69/RenPyHub-Plugin/wiki/documentation%E2%80%90esp"> Documentación de Ren'PyHub </a>
</h5>