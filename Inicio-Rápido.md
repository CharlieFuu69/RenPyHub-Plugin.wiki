<p align="center">
  <img width="100%" height="100%" alt="renpyhub-banner" src="https://github.com/user-attachments/assets/d5f08eee-eb7a-4868-8e76-106aba25962d" />
</p>

<h5 align = "center"> Inicio rápido </h5>

### 1. Adquirir el proyecto de ejemplo.

Actualmente Ren'PyHub pone a disposición de todos los usuarios un proyecto de ejemplo que contiene el flujo de trabajo esperado para el sistema de descargas, incluyendo un diseño de UI de prueba.

Puedes adquirir el proyecto de prueba yendo al **[Release más reciente]()**, o bien, clonando directamente el repositorio en tu directorio de proyectos de Ren'Py, usando el siguiente comando:
```
git clone https://github.com/CharlieFuu69/RenPy_Asset_Download_Complement.git
```

Este proyecto de prueba está ajustado para realizar la descarga de tres archivos de muestra (bytes vacíos) de 150 MB cada uno. El código que da vida al plugin se encuentra dentro de la carpeta `/game/RenPyHub-Plugin`, por si quieres examinarlo.


### 2. ¿Qué necesitas para implementar este plugin en tu juego?

Este plugin está creado principalmente con el propósito de manejar paquetes RPA de tu juego, aunque también puede manejar otro tipo de archivos sin problemas. Si lo quieres usar para gestionar principalmente paquetes RPA de tu juego, entonces necesitas tener en cuenta los siguientes requisitos:

* **2.1. SEPARAR EL "CÓDIGO PRINCIPAL" DEL "CÓDIGO SECUNDARIO" DE TU JUEGO:**
    
    Para gestionar aquellos paquetes que contengan código de tu juego, debes asumir que tu juego tiene **"assets esenciales"** para ejecutarse, y también **"assets secundarios"**. Puedes considerar como "assets esenciales" a los assets y scripts que te entrega Ren'Py por defecto (como `gui.rpy`, `options.rpy`, `screens.rpy`), las imágenes por defecto de `/game/gui`, y cualquier script que contenga a tu `label splashscreen` (la pantalla de presentación) y el `label start` (si no se encuentra, Ren'Py retornará una excepción de `could not find label start`).

    Estos archivos de código y recursos que son los principales del juego, deben estar en un paquete RPA desde que el jugador descarga el archivo ZIP con tu juego. Por supuesto, el plugin de Ren'PyHub debe estar también presente como parte de ese paquete que contiene los recursos principales, pues es el encargado de descargar los paquetes RPA adicionales con los recursos secundarios. Considera como "recursos secundarios" a los scripts que contienen el código de la historia de tu juego, y los assets que son utilizados en el código de la historia.

* **2.2. CREAR UN REPOSITORIO DE GITHUB (PRIVADO O PÚBLICO):**

    Esto es esencial si se trata de utilizar Ren'PyHub, ya que el plugin consiste en utilizar la infraestructura de GitHub como CDN del juego. Crea un repositorio privado o público (según sea tu preferencia), y dentro de tu repositorio crea un **"Release"** con un tag sencillo. Deposita todos los paquetes RPA que constituyen los assets secundarios de tu juego