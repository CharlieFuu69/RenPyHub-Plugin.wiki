<p align="center">
  <img width="100%" height="100%" alt="renpyhub-banner" src="https://github.com/user-attachments/assets/c69c9d56-8cf5-4e39-bc3f-170b5f116c94" />
</p>

<h3 align = "center"> Documentación de Ren'PyHub </h3>

En esta sección verás de manera más detallada el uso de las clases, funciones y ajustes que Ren'PyHub pone a disposición de tu proyecto, lo que ayudará a que entiendas el "por qué" del flujo de trabajo que este plugin necesita para su correcto funcionamiento.

> [!NOTE]
> _En esta documentación se asume que tienes conocimientos abundantes de Python, tanto para elementos programáticos como también, terminología técnica._

---

### 1. Script de ajustes (`/RenPyHub-Plugin/config.rpy`).

El script `config.rpy` tiene como propósito configurar el entorno de trabajo de Ren'PyHub para tu juego, casi como si fuera rellenar un formulario. A continuación se indicará en detalle las constantes de configuración de este este script.

* **1.1. Constante `IS_PUBLIC_REPO` (bool):**