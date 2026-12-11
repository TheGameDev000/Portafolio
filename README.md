# Portafolio

## Uso
```bash
npm install
npm run dev      # desarrollo
npm run build    # producción (carpeta dist/)
```

## Dónde editar
- `src/data/profile.js`  → nombre, intro, enlaces, habilidades.
- `src/data/projects.js` → proyectos.
- Capturas: en `public/projects/` y la ruta en `image` (ej. `"/projects/app.png"`).
- `src/styles/global.css` → colores y fuentes en la sección `:root`.

## Idiomas y tema
- Textos de la interfaz (botones, títulos de sección): `src/i18n/ui.js`.
- Contenido: dentro de `i18n: { es: {...}, en: {...} }` en `profile.js` y `projects.js`.
  Lo vacío en inglés se muestra en español.
- Para un idioma nuevo (ej. `fr`): agregar su bloque en `ui.js` y en cada `i18n` de los datos.
- El tema (claro/oscuro) respeta el del sistema la primera vez y luego recuerda la elección.
  Los colores del modo oscuro están en `global.css`, bloque `:root[data-theme="dark"]`.

## Estructura
```
src/
  data/         ← contenido (editar)
  i18n/         ← idiomas: ui.js (textos fijos), contexto y helper de traducción
  theme/        ← contexto del modo claro/oscuro
  components/   ← Header, Hero, Projects, ProjectDetail, Preview, About, Contact, LanguageToggle, ThemeToggle
  styles/       ← global.css
```
