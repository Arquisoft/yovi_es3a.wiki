# 📅 Acta de reunión — 18 de febrero de 2026
## Asunto: Selección de la base de datos del proyecto

### Asistentes: 
- [x] Ben
- [x] Emilio
- [x] Andrés
- [x] Carmen
- [x] Carlos

### ✏️ Decisión adoptada
Tras evaluar las alternativas disponibles, se ha decidido por unanimidad emplear MongoDB como sistema de gestión de base de datos del proyecto.

### Justificación
Se optó por una base de datos no relacional por los siguientes motivos:

Compatibilidad con el stack tecnológico. El servicio [users](vscode-file://vscode-app/c:/Users/namas/AppData/Local/Programs/Microsoft%20VS%20Code/b6a47e94e3/resources/app/out/vs/code/electron-browser/workbench/workbench.html) está desarrollado en Node.js/Express, ecosistema donde MongoDB cuenta con soporte nativo a través de la librería Mongoose, lo que simplifica la integración.
Flexibilidad de esquema. Al encontrarse el modelo de datos aún en fase de definición, un esquema flexible permite iterar con rapidez sin necesidad de migraciones formales.
Facilidad de despliegue con Docker. MongoDB dispone de una imagen oficial ligera que se integra directamente en el [docker-compose.yml](vscode-file://vscode-app/c:/Users/namas/AppData/Local/Programs/Microsoft%20VS%20Code/b6a47e94e3/resources/app/out/vs/code/electron-browser/workbench/workbench.html) existente, alineándose con la estrategia de contenedorización del proyecto.
Escalabilidad horizontal. De cara a futuras necesidades, MongoDB ofrece mecanismos nativos de réplica y particionamiento.