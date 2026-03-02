# PerroGato Landing Page 🐶🐱

Landing page estática para PerroGato, una tienda de productos para mascotas (perros y gatos).

## Tecnologías

- **Astro** - Framework de desarrollo web estático
- HTML5 semántico
- CSS moderno con variables, Grid y Flexbox
- Diseño responsive

## Características

- ✅ Header con navegación
- ✅ Sección hero con slider
- ✅ Sección de promociones
- ✅ Catálogo de productos recientes
- ✅ Footer con información de contacto
- ✅ Diseño responsive para móviles y tablets
- ✅ Configurado para GitHub Pages

## Instalación y Desarrollo

### Requisitos previos

- Node.js 18+ 
- npm

### Instalación de dependencias

```bash
npm install
```

### Ejecutar en modo desarrollo

```bash
npm run dev
```

El sitio estará disponible en `http://localhost:4321`

### Construir para producción

```bash
npm run build
```

Los archivos estáticos se generarán en la carpeta `docs/` (configurado para GitHub Pages).

### Vista previa de la build

```bash
npm run preview
```

## Configuración para GitHub Pages

El proyecto está configurado en `astro.config.mjs` para GitHub Pages:

- `output: 'static'` - Generación estática
- `outDir: 'docs'` - Archivos de salida en /docs
- `site` y `base` - URLs configuradas para el repositorio

### Desplegar en GitHub Pages

1. Hacer commit y push de los cambios
2. En GitHub, ir a Settings > Pages
3. Seleccionar la rama `main` (o la rama correspondiente)
4. Seleccionar `/docs` como carpeta de origen
5. Guardar y esperar el despliegue

## Estructura del Proyecto

```
perrogato-landing/
├── public/              # Archivos estáticos
├── src/
│   ├── components/      # Componentes reutilizables
│   │   ├── Header.astro
│   │   ├── HeroSlider.astro
│   │   ├── Promotions.astro
│   │   ├── Products.astro
│   │   └── Footer.astro
│   ├── layouts/         # Layouts base
│   │   └── Layout.astro
│   └── pages/           # Páginas del sitio
│       └── index.astro
├── astro.config.mjs     # Configuración de Astro
└── package.json
```

## Secciones de la Landing Page

1. **Header**: Navegación principal con logo
2. **Hero Slider**: Sección destacada con llamado a la acción
3. **Promociones**: Ofertas especiales y descuentos
4. **Productos Recientes**: Catálogo de productos para perros y gatos
5. **Footer**: Información de contacto y enlaces

## Personalización

Los colores principales se pueden modificar en `src/layouts/Layout.astro` en las variables CSS:

```css
:root {
  --color-primary: #ff6b35;
  --color-secondary: #004e89;
  --color-accent: #f77f00;
  /* ... más variables */
}
```

## Licencia

Este proyecto fue creado como ejemplo de landing page estática con Astro.
