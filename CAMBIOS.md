# Registro de cambios — Indie Lab Ecuador

El proyecto se construye por tareas según `pack/prompts.md`. Las siguientes tareas componen únicamente la **Entrega 2 / Avance**.

## 2026-12-05 — Corrección del Prompt 01 · Fuentes locales
- Incorporadas Space Grotesk y Manrope variables e IBM Plex Mono Regular y Medium en `pack/fuentes/`, con sus licencias OFL.
- Eliminada la importación remota de Google Fonts y configurada la carga local mediante `@font-face` en `src/styles/global.css`.
- Se conserva la identidad visual original.

## 2026-11-11 — Prompt 04 · Inicio · La escena independiente
- Archivos: `src/components/inicio/Escenaindependiente.astro`, `src/pages/index.astro`, `src/styles/global.css`.
- Cambios: sección del manifiesto, fotografía temporal con texto alternativo, dos párrafos originales y tres franjas de identidad numeradas; disposición responsive.
- Contenido: textos transcritos del brief, sin modificaciones.

## 2026-11-11 — Prompt 03 · Inicio · Portada
- Archivos: `src/components/inicio/Portada.astro`, `src/pages/index.astro`, `src/styles/global.css`.
- Cambios: hero con encabezado, título principal, descripción, dos llamadas a la acción, banda GENERACIÓN 001, lectura de nivel y sugerencia de scroll. Fondo de escenario abstracto hasta disponer de la foto temporal autorizada.
- Accesibilidad: un único `h1` en Inicio; CTA con contraste aprobado.

## 2026-11-11 — Prompt 02 · Marco
- Archivos: `src/datos/sitio.ts`, `src/components/Encabezado.astro`, `src/components/PiePagina.astro`, `src/layouts/Layout.astro`, `src/pages/*.astro`, `public/favicon.svg`, `public/indie-lab-logo.svg`.
- Cambios: ocho rutas, título de pestaña, menú desplegable accesible en móvil/tablet, barra en escritorio, header fijo, pie de página con contacto y redes etiquetados como «próximamente».
- Plantilla: retirados `Comprobacion.astro` y `Pasos.astro` y reemplazada la portada de ejemplo.

## 2026-11-11 — Prompt 01 · Identidad
- Archivos: `src/styles/global.css`, `src/components/ui/Contenedor.astro`, `package.json`, `pack/`.
- Cambios: siete tokens cromáticos documentados en el brief, contraste AA para los cuatro pares obligatorios, esquinas rectas, borde 1px, sombra ninguna, ancho max-w-7xl y animación sutil con respeto de movimiento reducido.
- Tipografías: Space Grotesk, Manrope e IBM Plex Mono mediante carga CSS remota temporal; archivos locales pendientes en el avance original (corregido el 2026-12-05).

## Inicio · Plantilla v3
- Archivos: estructura original de `mi-sitio.zip`.
- Cambios: punto de partida oficial del Proyecto 2.

## Verificación local del avance (sin registrar como prompt nuevo)
- `npm run marca`: **OK**, cuatro contrastes superiores a 4.5:1.
- `npm run verificar`: **pendiente de ejecutar** en un entorno con npm instalado y dependencias descargadas; la preparación offline no consiguió instalar todos los paquetes.

## Parcial 3
- Logo horizontal extraído del plan P3; portada con imagen de concierto referencial del pack.
- Contenido de las ocho rutas, llamadas a acción, galería de tracks con selección, arrastre y fichas individuales.
- Formularios con validación local, acordeón FAQ, canales configurables y privacidad. Sin envío real hasta configurar endpoint oficial.
- Se conservan fuentes locales y paleta. Fotografías referenciales existentes: reemplazar por material autorizado de artistas antes de publicar. Datos y respuestas pendientes se identifican explícitamente.
