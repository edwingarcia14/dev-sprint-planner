# 📅 DevSprint Planner | Tablero Kanban Interactivo & API Drag and Drop (ES Modules)

> ⏳ **Estado del Proyecto:** *Próximamente disponible en producción*. La arquitectura, los estilos y la lógica del negocio están desarrolladas. Actualmente se encuentra configurada la página de espera mientras finaliza el despliegue de la versión interactiva completa.

**DevSprint Planner** es una aplicación web interactiva de alto rendimiento diseñada para la gestión ágil de tareas de desarrollo de software en sprints de ingeniería. La plataforma implementa de forma 100% nativa la API de **Drag and Drop** del navegador para manipular estados en memoria de manera fluida, garantizando un flujo de datos unidireccional y una reactividad limpia sin depender de librerías externas.

Este proyecto consolida una arquitectura modular desacoplada basada en componentes puros, demostrando que es perfectamente viable construir interfaces interactivas, accesibles y robustas utilizando **Vanilla JavaScript** y buenas prácticas de ingeniería frontend.

## 🖼️ Vista Previa del Sitio

<p align="center">
  <img src="assets/img/dev-sprint-planner.png" alt="Vista previa del Tablero Kanban Interactivo" width="100%" />
</p>

## 🛠️ Tecnologías y Enfoque de Desarrollo

El sistema se diseñó bajo los estándares más estrictos del desarrollo web moderno, erradicando por completo el uso de contenedores genéricos y priorizando la semántica estructural y el rendimiento elástico:

* **HTML5 Semántico Estricto & Accesibilidad Universal (A11y):** Cumplimiento absoluto de la regla de **CERO etiquetas genéricas (`<div>`)**. La estructura de todo el sistema se sostiene sobre elementos nativos puros (`<header>`, `<main>`, `<aside>`, `<section>`, `<article>`, `<legend>`, `<form>`), vinculados dinámicamente con atributos ARIA (`role="list"`, `draggable="true"`, `aria-grabbed`) para brindar soporte nativo a lectores de pantalla durante las acciones de arrastre.
* **CSS Realmente Elástico y Ultra-Minimalista Dark:** Interfaz de usuario diseñada bajo una estética *Dark-Deep* optimizada para desarrolladores, utilizando una paleta de acentos violetas y púrpuras digitales. Se respeta un formato estricto de decimales sin el cero a la izquierda (`padding: .5rem;`), eliminación total de la directiva `!important` y un diseño *Mobile-First* blindado y fluido hasta pantallas críticas de 320px sin desbordamiento.
* **JavaScript Modular (ESM) & Manipulación de Estado Desacoplada:** Flujo de trabajo completamente dividido mediante módulos nativos de ES6. La aplicación separa drásticamente el punto de entrada global (`main.js`), la gestión del estado y el motor del Drag & Drop (`app.js`), y el renderizado dinámico de plantillas literales (`kanban.js`). Queda estrictamente prohibida la inyección de estilos en línea vía JS (`.style`), controlando todo el feedback visual (zonas iluminadas y opacidades) mediante conmutación elástica de clases CSS (`classList`).

## 📂 Arquitectura del Repositorio

La distribución de directorios mantiene un desacoplamiento limpio ideal para entornos Unix/Linux Mint:

```text
dev-sprint-planner/
├── assets/
│    └── icons/                 # Favicon e iconos SVG limpios
├── css/
│   └── style.css               # Estilos globales y específicos del tablero (Violet Theme)
├── js/
│   ├── main.js                 # Inicializador de la aplicación (Entry point)
│   ├── app.js                  # Orquestador del estado y lógica del Kanban
│   ├── components/
│   │   └── kanban.js           # Renderizador dinámico de columnas y tarjetas (Sin divs)
│   └── utils/
│       └── mock-tasks.js       # Set de datos inicial (Mock de tareas del sprint)
├── index.html                  # Punto de entrada HTML5 estrictamente semántico
├── LICENSE                     # Licencia del proyecto (MIT)
└── README.md                   # Documentación técnica del repositorio
```

## 🔮 Características Implementadas

* **🎛️ API Drag and Drop Nativa:** Arrastre interactivo de tarjetas entre las columnas "Por Hacer", "En Progreso", "Bloqueado" y "Completado", con cálculo dinámico del estado del arreglo en memoria.
* **📈 Analítica del Sprint en Tiempo Real:** Barra lateral con contadores automatizados por estado y un indicador elástico del porcentaje global de productividad del sprint.
* **🔍 Filtrado Reactivo Instantáneo:** Barra de búsqueda integrada en el header que filtra de forma sutil y eficiente las tarjetas por su código identificador (`DEV-XXX`) o palabras clave en el título.
* **📱 Layout Colapsable Elástico:** Panel lateral de métricas con capacidad de contraerse para maximizar el área de trabajo del tablero en pantallas compactas o portátiles.

## 💡 Cómo Ejecutar el Proyecto

1. Clona este repositorio en tu entorno local.
2. Al estar construido sobre la base de JavaScript Modular Nativo (`import`/`export`), requiere obligatoriamente ser servido mediante un protocolo HTTP. Puedes levantarlo usando **Live Server** en tu editor de código o ejecutando en tu terminal de Linux:
   ```bash
   python3 -m http.server 8080
   ```
3. Abre tu navegador en http://localhost:8080 y arrastra las tareas para gestionar el sprint.

## 📝 Licencia

Este proyecto está bajo la Licencia MIT. Consulta el archivo [LICENSE](LICENSE) para más detalles.

---
<p align="center">
  <img src="assets/brand/logo.png" alt="Sello Many" width="45" />
  <br />
  <sub><b>Desarrollado por Edwin García</b> | 2026</sub>
</p>
