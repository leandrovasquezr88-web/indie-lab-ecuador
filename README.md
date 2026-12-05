# Indie Lab Ecuador — Proyecto 2 / Entrega 2 (Avance)

Sitio multipágina a partir de **mi-sitio.zip**, plantilla v3 de la asignatura. Astro + Tailwind CSS + Motion. La identidad, contenido y rutas están definidos en `pack/brief.md`.

## Abrir en VS Code

1. Abre la carpeta `indie-lab-ecuador` (la que contiene `package.json`).
2. En la terminal, ejecuta `npm install` y luego `npm run dev`.
3. Abre <http://localhost:4321> y revisa a 360, 768 y 1280 px.
4. Ejecuta `npm run verificar` y comprueba que termina sin errores.

## Avance implementado

- Pack de la entrega 1 integrado sin perder el plan, el brief ni los prompts.
- Identidad y siete tokens, opciones de forma, navegación y Motion.
- Ocho páginas con navegación y títulos; Inicio contiene **Portada** y **Escena independiente**, cada una en un componente.
- `CAMBIOS.md` documenta las tareas 01 a 04.

## Por completar en la entrega 3

Las secciones de El programa, Qué hacemos, Artistas, Alianzas, Postula, Contacto, FAQ y Privacidad. Las páginas están creadas, pero sus secciones de contenido aún no se han implementado por corresponder a los prompts 05–13. Los formularios no deben enviar datos hasta que exista un destinatario autorizado.

**Fuentes:** La hoja de estilos utiliza temporalmente Google Fonts para reproducir el aspecto visual, con fuentes del sistema de respaldo. Para cumplir literalmente el requisito de fuentes **locales** de la plantilla, deben añadirse los archivos originales de licencia libre en `pack/fuentes` y sustituir la importación remota por `@font-face`. Los nombres y descargas recomendados están en `pack/fuentes/LEEME-fuentes.txt`.

**Imagen de portada:** Se usa el fondo oscuro con haces decorativos, según el brief, hasta incorporar una foto autorizada sin texto incrustado.

**Contacto y redes:** Aparecen como «próximamente» en el brief. No se han inventado correos, cuentas o enlaces.

## Entrega

Comprime la carpeta `indie-lab-ecuador` completa, **sin** `node_modules` ni `dist`, para subir a Canvas. No adjuntes este README por separado.

## Estado de verificación del paquete preparado

- La revisión de tokens y contraste con `npm run marca` **pasó** (17.11:1, 13.99:1, 8.85:1 y 10.51:1).
- En el entorno de preparación no se pudieron instalar todas las dependencias de npm por falta de acceso al registro de paquetes. Por ese motivo, aquí **no fue posible completar** `npm run verificar` ni probar el renderizado real en el navegador. Debe ejecutarse en el equipo del estudiante luego de `npm install`; cualquier error debe corregirse antes de subir a Canvas.
- Se mantuvieron las reglas `.clinerules/` y los prompts para que la implementación pueda repasarse con Cline, siguiendo el flujo de Plan → Act.

## Parcial 3: prueba local
Usar Node.js compatible con package.json. Ejecutar `npm ci`, `npm run dev` y `npm run verificar`.
Configurar los canales y el endpoint en `src/datos/contacto.ts` únicamente con datos oficiales. El endpoint debe aceptar POST multipart/form-data y permitir el origen del sitio; debe validar y proteger los datos en servidor. Sin endpoint los formularios solo validan, no envían. Las fichas de artistas son plazas de convocatoria, no perfiles confirmados. Las fotos existentes del pack son referenciales y requieren revisión de autorización antes de publicar.
Pruebas pendientes en navegador: 360/768/1280 px, menú, galería con flechas/arrastre/táctil, fichas, validación y envío real una vez configurado. La revisión de contraste pasó; la compilación local en Linux no pudo ejecutarse por dependencias nativas de Windows incluidas en el ZIP original.
