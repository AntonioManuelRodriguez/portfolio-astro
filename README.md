# Portfolio · Antonio Manuel Rodríguez

Mi portfolio personal, hecho con **[Astro](https://astro.build)**. Empezó como una web en HTML y CSS a pelo y lo pasé a Astro para tenerlo más ordenado, más rápido y más fácil de actualizar.

## Qué hay dentro

- **Inicio** con presentación y una demo animada (`PlatformDemo.astro`).
- **Sobre mí**: de dónde vengo y qué estoy estudiando (DAM en el IES Delgado Hernández).
- **Stack**: las tecnologías con las que trabajo.
- **Proyectos**: tarjetas con lo que he hecho.
- **Contacto**: email, GitHub y LinkedIn.

## Tecnologías

- Astro 7
- HTML + CSS propio (sin frameworks de CSS)
- Fuente Bricolage Grotesque (vía Fontsource)

## Estructura

```
src/
├── pages/index.astro          # Página principal (datos editables arriba del todo)
├── components/PlatformDemo.astro
└── styles/global.css
public/
└── favicon.svg
```

## Arrancarlo en local

Necesitas **Node.js 18+**.

```bash
git clone https://github.com/AntonioManuelRodriguez/PortFolio-Astro-AMRP.git
cd PortFolio-Astro-AMRP
npm install
npm run dev        # abre http://localhost:4321
```

Para generar la versión final:

```bash
npm run build      # crea la carpeta dist/
npm run preview    # la sirve en local para probarla
```

## Cambiar mis datos

Todo lo que cambia a menudo (email, enlaces, stack y proyectos) está en las constantes del principio de `src/pages/index.astro`. No hace falta tocar el HTML.

## Autor

**Antonio Manuel Rodríguez Palenzuela (Kyle)**, estudiante de DAM.
[GitHub](https://github.com/AntonioManuelRodriguez)
