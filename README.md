# Zen Browser + Moodle Centros — Cristal Translúcido (Glass Theme)

Paquete listo para usar con el tema oscuro de cristal translúcido para **Moodle Centros (Junta de Andalucía)** y la configuración de **alta transparencia** para **Zen Browser** en Windows 11 (`Transparent Zen` + `Zen-Nebula` + `Zen Internet`).

## Archivos incluidos

- `moodle-centros.css` — Tema oscuro de cristal translúcido para `educacionadistancia.juntadeandalucia.es` y el login **Acceso Único Educación (CAS)** en `edea.juntadeandalucia.es` (Área personal con portadas de cursos, `Vista de cursos` alineado, pestañas `format-onetopic`, actividades/tareas sin recuadros dobles, logo `moodle centros` nítido, iconos superiores claros y footer EU/Junta legible).
- `nebula-config.css` — Configuración de `Zen-Nebula` con las 21 variables `--var-nebula-*` definidas (necesario si se instala sin *Sine*), ajustada a **alta transparencia** (`blur 20px`, `saturate 150%`, `ui-tint 0.08`, `website-tint 0`).
- `userChrome.css` — Importa `nebula/chrome.css` + compatibilidad con `Transparent Zen` y *Acrylic* de Windows 11.
- `userContent.css` — Importa `nebula/content.css` + `moodle-centros.css`.

## Requisitos

1. **Windows 11** con *Ajustes → Personalización → Colores → Efectos de transparencia* **activado**.
2. **Zen Browser** (probado en `1.27.1b`).
3. En Zen Mods: **Transparent Zen** (`sameerasw`).
4. Opcional para hacer translúcidas otras webs (YouTube, GitHub, Reddit...): extensión **Zen Internet** (`sameerasw`) desde Firefox Add-ons.
   - *Importante (Manifest V3):* abre `about:addons` → **Zen Internet** → **Permisos** → activa **«Acceder a tus datos para todos los sitios web»** (`<all_urls>`), si no dará `NetworkError` al descargar estilos.

## Instalación rápida

1. Cierra Zen Browser por completo.
2. Abre tu carpeta de perfil de Zen (`about:support` → *Carpeta de perfil* → entra en `chrome\`).
3. Copia `moodle-centros.css` y `userContent.css` dentro de `chrome\`.
   - Si ya tienes tu propio `userContent.css`, añade solo al final: `@import url("moodle-centros.css");`.
4. Si también quieres el aspecto transparente completo de **Zen-Nebula**:
   - Descarga `nebula/` desde `https://github.com/JustAdumbPrsn/Zen-Nebula` (`main`) y colócala en `chrome\nebula\`.
   - Reemplaza `chrome\nebula\config.css` por `nebula-config.css`.
   - Copia `userChrome.css` en `chrome\`.
5. En `about:config` de Zen, asegúrate de tener:
   - `browser.tabs.allow_transparent_browser` = `true`
   - `toolkit.legacyUserProfileCustomizations.stylesheets` = `true`
   - `widget.transparent-windows` = `true`
   - `widget.windows.mica` = `true`
   - `widget.windows.mica.toplevel-backdrop` = `2` *(Acrylic)*
   - `zen.theme.gradient.show-custom-colors` = `true`
6. Abre Zen Browser de nuevo y recarga Moodle Centros (`Ctrl+Shift+R`).