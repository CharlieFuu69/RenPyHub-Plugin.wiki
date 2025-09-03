<p align="center">
  <img width="100%" height="100%" alt="renpyhub-banner" src="https://github.com/user-attachments/assets/c69c9d56-8cf5-4e39-bc3f-170b5f116c94" />
</p>

<h3 align = "center"> Documentación de Ren'PyHub </h3>

En esta sección verás de manera más detallada el uso de las clases, funciones y ajustes que Ren'PyHub pone a disposición de tu proyecto, lo que ayudará a que entiendas el "por qué" del flujo de trabajo que este plugin necesita para su correcto funcionamiento.

> [!NOTE]
> _En esta documentación se asume que tienes conocimientos abundantes de Python, tanto para elementos programáticos como también, terminología técnica._

---

### 1. Constantes de ajustes (`/RenPyHub-Plugin/config.rpy`).

El script `config.rpy` tiene como propósito configurar el entorno de trabajo de Ren'PyHub para tu juego, casi como si fuera rellenar un formulario. A continuación se indicará en detalle las constantes de configuración de este este script.

* **1.1. `IS_PUBLIC_REPO` (bool):**
  
  Esta constante le indica a los manipuladores de datos sobre el tipo de repositorio que quieres usar con Ren'PyHub. Establece esta constante como `True` si es un repositorio público, y `False` si es privado.

  _(Por defecto: `True`)_


* **1.2. `FINE_GRAINED_TOKEN` (None/str):**

  Esta constante espera recibir una string con el Token de acceso (si es que creaste un _Fine-grained token_ en GitHub). Si has creado un Token, este debe tener los permisos <ins>limitados a solo lectura</ins> por seguridad, cuyo procedimiento de creación se indicará más adelante.

  Es de carácter obligatorio incluir un Token si usas un repositorio privado y estableces a `IS_PUBLIC_REPO` como `False`.

  _(Por defecto: `None`)_


* **1.3. `GITHUB_USERNAME` (str):**

  Esta constante espera recibir una string con el Username de tu cuenta de GitHub. Si no estás seguro de tu Username, puedes ir al inicio de tu repositorio y localizarlo en la URL de la misma, por ejemplo:
  
  ```
  https://github.com/CharlieFuu69/RenPyHub-Plugin
                    |------------|---------------|
                       Username        Repo
  ```

  _(Por defecto: `""`)_


* **1.4. `REPO_NAME` (str):**

  Esta constante espera recibir una string con el nombre de tu repositorio donde alojarás los recursos de tu juego. Si tampoco estás seguro, usa como referencia el ejemplo del **punto 1.3**.

  _(Por defecto: `""`)_


* **1.5. `RELEASE_TAG` (str):**

  Esta constante espera recibir una string con el Tag del release que contiene los recursos de tu juego. Al crear un release en tu repositorio, el tag estará visible junto a un símbolo de etiqueta:

  <img width="362" height="85" alt="image" src="https://github.com/user-attachments/assets/1e52beee-5640-4f7a-a5d6-5036eab8844d" />

  _(Por defecto: `""`)_


* **1.6. `GAME_WEBSITE_URL` (str)**

  Esta constante espera recibir una string con la URL que apunte hacia tu sitio web o perfil de tienda (como Steam o Itch). Esto tiene el objetivo de actuar como un hipervínculo que abra tu sitio web en el navegador de la computadora, para que el jugador descargue el nuevo ejecutable que has creado, en caso de que tu actualización implique hacer cambios en los "recursos esenciales" de tu juego.

  _(Por defecto: `""`)_

---

### 2. Manipuladores de datos (`/RenPyHub-Plugin/handlers.rpy`).

El script `handlers.rpy` contiene el "núcleo" de Ren'PyHub, es decir, los elementos que controlan todo lo referente a las peticiones HTTP, la comprobación de actualizaciones y la descarga de datos. A continuación se indican las clases, métodos y funciones necesarias para trabajar con el plugin:

* **2.1. Clase `UpdateHandler(**kwargs)`:**

  Esta clase es un gestor completo para manipular las actualizaciones de paquetes en el juego, al utilizar GitHub como CDN para el juego.

  Parámetros de palabra clave al instanciar (Opcionales):

  - **`bufsize` (int):**
    Si quieres modificar el tamaño de búfer utilizado para el escaneo de paquetes locales, este debe ser un número entero indicando el tamaño en bytes, idealmente un múltiplo de 8.

    _(Por defecto: `1048576` bytes)_

  - **`http_timeout` (int):**
    Este valor corresponde al tiempo en segundos, antes de considerar una conexión como 'tiempo de respuesta agotado'.

    _(Por defecto: `10`)_


  Los siguientes atributos de la clase almacenan información al buscar actualizaciones:

  - **`UpdateHandler.info` (dict):**

    Un diccionario que contiene los datos ingresados en el archivo de control `game_status.json` del repositorio.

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

    Una lista de diccionarios de aquellos paquetes de recursos que necesiten ser actualizados, o que estén pendientes de descargar. La estructura es similar a `UpdateHandler.resources`.

  - **`UpdateHandler.download_size` (int):**
 
    Si hay paquetes pendientes de descargar, este atributo posee el tamaño total de descarga esperada, en bytes.