# Web Café-Bar Sacacorchos (Astro)

Web del Café-Bar Sacacorchos montada con **Astro**. El navbar, el footer y el logo
son **componentes únicos** (`src/components/`), así que se escriben una sola vez y se
reutilizan en todas las páginas.

## Estructura
- `src/components/` → `Navbar.astro`, `Footer.astro`, `Logo.astro`
- `src/layouts/Base.astro` → la plantilla (head + navbar + contenido + footer + scripts)
- `src/pages/` → una página por archivo:
  - `index.astro` → la web (hero, carta, Instagram/Behold, contacto)
  - `menus-navidad.astro` → Menús de Navidad (45€ / 35€ / 25€)
- `src/styles/global.css` → todos los estilos
- `public/` → imágenes, cartas en PDF y carteles (se sirven tal cual)

## Añadir una página nueva
Crea `src/pages/lo-que-sea.astro` con:
```astro
---
import Base from "../layouts/Base.astro";
---
<Base title="Título · Café-Bar Sacacorchos">
  <main> ...tu contenido... </main>
</Base>
```
El navbar y el footer ya vienen incluidos. Para añadirla al menú, edita `src/components/Navbar.astro`.

## Ver en local (opcional, necesita Node 18+)
```
npm install
npm run dev      # abre http://localhost:4321
npm run build    # genera la web estática en dist/
```

## Subir a Vercel (recomendado)
1. Sube esta carpeta a un repositorio de **GitHub**.
2. En vercel.com → **Add New → Project → Import** ese repositorio.
3. Vercel detecta Astro solo y compila en cada cambio que subas a GitHub.
   (Framework: Astro · Build: `astro build` · Output: `dist`)

Alternativa sin GitHub: `npm run build` y arrastra la carpeta **dist/** a Vercel.
