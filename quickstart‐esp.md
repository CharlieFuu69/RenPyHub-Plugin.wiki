<p align="center">
  <img width="100%" height="100%" alt="renpyhub-banner" src="https://github.com/user-attachments/assets/c69c9d56-8cf5-4e39-bc3f-170b5f116c94" />
</p>

<h2 align = "center"> Inicio rápido </h2>

## 1. Adquirir el proyecto de ejemplo.

Actualmente Ren'PyHub pone a disposición de todos los usuarios un proyecto de ejemplo que contiene el flujo de trabajo esperado para el sistema de descargas, incluyendo un diseño de UI de prueba.

Puedes adquirir el proyecto de prueba yendo al **[Release más reciente]()**, o bien, clonando directamente el repositorio en tu directorio de proyectos de Ren'Py, usando el siguiente comando:
```
git clone https://github.com/CharlieFuu69/RenPyHub-Plugin.git
```

Este proyecto de prueba está ajustado para realizar la descarga de tres archivos de muestra (bytes vacíos) de 150 MB cada uno. El código que da vida al plugin se encuentra dentro de la carpeta `/game/RenPyHub-Plugin`, por si quieres examinarlo.

---

## 2. ¿Qué scripts contiene el proyecto de prueba?

Aquí te va un resumen explicado al detalle, de qué contiene exactamente el proyecto de muestra de Ren'PyHub. Mira a continuación:

* **2.1. Script `/game/RenPyHub-Plugin/handlers.rpy`:**

  Este script contiene los manipuladores de datos necesarios para manejar los procedimientos de comprobación de actualizaciones (clase `UpdateHandler()`) y el gestor de descarga de recursos (clase `DownloadHandler()`).

* **2.2. Script `/game/RenPyHub-Plugin/screens.rpy`:**

  Este script contiene la interfaz de muestra para mostrar cada actividad posible en el flujo de trabajo general de Ren'PyHub, así como también los bloques de estilos adicionales para cuestiones de estética. En detalle estas son las screens presentes en el script, y su utilidad esperada:

  - **2.2.1. Screen `check_updates`:**

    Esta screen posee el flujo de trabajo para la búsqueda de actualizaciones de recursos. Espera hasta que el proceso de comprobación finalice, o bien, aborda los errores que hayan ocurrido durante la comprobación, generalmente ocasionados por fallos de conexión a internet. En un caso de uso real, esta screen y su flujo deben estar presentes de manera obligatoria.

  - **2.2.2. Screen `download_assets`:**
 
    <img width="60%" height="60%" alt="image" src="https://github.com/user-attachments/assets/aa27962a-ef64-462c-ba59-7d1fddbe9ffc" />
 
    Esta screen posee el flujo de trabajo para la descarga de recursos (en caso de que sea requerido). Al igual que en la screen `check_updates`, esta screen espera hasta que el proceso de descarga de datos termine, o bien, aborda los errores que hayan ocurrido durante la descarga. En un caso de uso real, esta screen y su flujo deben estar presentes de manera obligatoria.

  - **2.2.3. Screen `msg_dl_confirmation`:**
 
    <img width="60%" height="60%" alt="image" src="https://github.com/user-attachments/assets/f0696317-b736-4848-93a9-48fa0c036358" />
 
    Esta screen es una ventana de notificación para confirmar una eventual descarga de recursos. Tiene como objetivo mostrar el tamaño total esperado a descargar, y avisar que la velocidad de descarga puede variar en función del tráfico presente en GitHub, o de la calidad de conexión a internet. En un caso de uso real, esta screen es opcional de agregar, pero es recomendable mostrarle al jugador una confirmación antes de descargar los recursos.

  - **2.2.4. Screen `msg_global_update`:**
 
    <img width="60%" height="60%" alt="image" src="https://github.com/user-attachments/assets/9793d7a2-4ebf-4ee7-9180-19516c2c2492" />

    Esta screen es una ventana de notificación para anunciar al jugador que hay una nueva versión disponible del juego. Se muestra si la versión adjuntada en el archivo de control `game_status.json` difiere de la versión existente en la constante `config.version` de `options.rpy`, con el objetivo de que el jugador vaya al sitio web del desarrollador y descargue el nuevo ejecutable compilado del juego. En un caso de uso real, se recomienda que esta screen sea implementada.

  - **2.2.5. Screen `msg_maintenance_notice`:**
 
    <img width="60%" height="60%" alt="image" src="https://github.com/user-attachments/assets/24572267-cc9f-4ab2-9c5e-049d183de0f4" />
 
    Esta screen es una ventana de notificación que se muestra cuando el juego se encuentra bajo labores de mantenimiento (si aplica), cuyo comportamiento es controlado desde el archivo de control `game_status.json`. En un caso de uso real, es meramente opcional el implementar labores de mantenimiento, pero puede ser útil si quieres que el jugador no acceda temporalmente al juego mientras estés actualizando paquetes alojados en tu repositorio de GitHub.

  - **2.2.6. Screen `msg_dl_network_error`:**
 
    <img width="60%" height="60%" alt="image" src="https://github.com/user-attachments/assets/79056316-ab93-489d-aa39-9a6fd5983d08" />
 
    Esta screen es una ventana de notificación que se muestra cuando ocurre un error de conexión durante el procedimiento de búsqueda de actualizaciones (`UpdateHandler()`) o durante la descarga de datos (`DownloadHandler()`). En un caso de uso real, esta screen debería ser implementada de manera obligatoria para poder notificar errores durante la marcha.

  - **2.2.7. Screen `msg_dl_complete`:**
 
    <img width="60%" height="60%" alt="image" src="https://github.com/user-attachments/assets/52bb5d45-9f37-4096-8daa-ad25bbc2fbf1" />
 
    Esta screen es una ventana de notificación que se muestra cuando el proceso de descarga de datos termina de manera exitosa. En un caso de uso real, se recomienda implementar esta screen para avisar al jugador de que el juego necesita ser reiniciado para aplicar los cambios.

* **2.3. Script `/game/RenPyHub-Plugin/config.rpy`:**
  
  Este script contiene la configuración necesaria para que Ren'PyHub funcione en cualquier juego. En términos más relajados, es como un formulario donde van los datos necesarios para que Ren'PyHub se ponga en contacto con GitHub, y haga su magia.

* **2.4. Script `/game/RenPyHub-Plugin/workflow.rpy`:**

  Este script contiene el flujo de trabajo estándar del plugin, tanto por la secuencia de búsqueda de actualizaciones como la secuencia para la descarga de datos y reinicio del juego al finalizar una descarga.

---

<h4 align = "center"> ¿Donde quieres ir ahora? </h4>
<h5 align = "center">
    <a href="https://github.com/CharlieFuu69/RenPyHub-Plugin/wiki"> Página principal </a> | 
    <a href="https://github.com/CharlieFuu69/RenPyHub-Plugin/wiki/advices%E2%80%90esp"> Indicaciones y recomendaciones </a>
</h5>