# Arquitectura Bosque

Sitio web de presentación para **Arquitectura Bosque**, una empresa dedicada a la construcción de viviendas en el bosque. La página reúne información de la empresa, modelos de vivienda y una galería de imágenes.

## Contenido

- Presentación principal y navegación por secciones.
- Sección «Sobre Nosotros».
- Tres modelos de vivienda: Básico, Premiere y Elite.
- Galería de imágenes.
- Datos telefónicos de contacto.
- Diseño adaptable a distintos tamaños de pantalla.

## Tecnologías

- HTML5
- CSS3
- Sass (archivos fuente en `src/scss/`)

El sitio utiliza el CSS disponible en `src/css/index.css`; no requiere instalar dependencias para visualizarlo.

## Cómo visualizarlo

Abre `index.html` en un navegador. También puedes iniciar un servidor web local desde la raíz del proyecto con Python:

```bash
python3 -m http.server 8000
```

Después visita [http://localhost:8000](http://localhost:8000).

También puedes ver el proyecto en [architecture](https://jesusfuentesgalindo.github.io/architecture/)

## Estructura del proyecto

```text
.
├── index.html
├── LICENCE
└── src
    ├── css
    │   └── index.css
    ├── img/ (imágenes del sitio y modelos)
    └── scss
        ├── index.scss
        └── partials
            ├── _globals.scss
            ├── _reset.scss
            └── _vars.scss
```

> Algunos textos descriptivos y enlaces de información de los modelos son contenido de muestra y pueden necesitar actualización.