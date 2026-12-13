# Charléa

Sitio web de Charléa: una portada principal, una página por cada línea de la marca y una carpeta con las invitaciones de demostración.

## Página principal

[https://charlea-in.github.io/LandPage/](https://charlea-in.github.io/LandPage/)

## Estructura del repositorio

```
/
├── index.html                  Portada principal
├── 404.html                    Redirecciones de enlaces antiguos
├── marcas/
│   ├── invitaciones.html       Charléa Invitaciones
│   ├── weddings/index.html     Charléa Weddings
│   ├── digital.html            Charléa Digital
│   └── solutions.html          Charléa Solutions
├── demos/
│   ├── compromiso-jacky-charlie/
│   ├── cumpleanos-jacky-19/
│   ├── xv-anos/
│   ├── boda-sofia-alejandro/
│   └── cumpleanos-17/
├── assets/
│   ├── brand/                  Logos, sello y favicon
│   └── covers/                 Imágenes de la portada
└── README.md
```

`404.html` conserva la compatibilidad: si alguien abre una ruta antigua (`/invitaciones.html`, `/demo2/`, `/Charleaweedings/`, etc.), lo redirige automáticamente a su nueva ubicación manteniendo el `?query` y el `#hash`.

## Páginas de cada marca

- [Charléa Invitaciones](https://charlea-in.github.io/LandPage/marcas/invitaciones.html) — cumpleaños, XV años y otras celebraciones. Edita `marcas/invitaciones.html`.
- [Charléa Weddings](https://charlea-in.github.io/LandPage/marcas/weddings/) — bodas y compromisos. Edita `marcas/weddings/index.html`.
- [Charléa Digital](https://charlea-in.github.io/LandPage/marcas/digital.html) — juegos y experiencias interactivas. Edita `marcas/digital.html`.
- [Charléa Solutions](https://charlea-in.github.io/LandPage/marcas/solutions.html) — páginas web y sistemas para negocios. Edita `marcas/solutions.html`.

Los demos de **barbería** y **salón** que se muestran en Solutions viven en repositorios independientes y se enlazan desde esa página:

- [Barbería — Norte Barbería](https://charlea-in.github.io/Barberia-Demo/)
- [Salón — Aurea Salón](https://charlea-in.github.io/Salon-demo/)

## ¿Qué archivo cambio?

- **Portada, descripción de las marcas o enlaces:** `index.html`.
- **Contenido de una submarca:** edita únicamente el HTML indicado arriba. Las páginas son independientes.
- **Invitaciones de demostración:** viven en `demos/`. Cada carpeta es autocontenida e incluye su propio `index.html` y sus imágenes o audio.
- **Logos, sello y favicon:** `assets/brand/`.
- **Imágenes de la portada:** `assets/covers/`.
- **Agregar una submarca:** crea su página en `marcas/`, agrega una tarjeta y su enlace en `index.html`, y añade la nueva URL a esta lista.
- **Agregar una demo:** crea su carpeta dentro de `demos/` y enlázala desde la página de la marca correspondiente.

Conserva las rutas relativas: cada página usa `../` para llegar a `assets/` o `demos/` según su ubicación.

## Publicar cambios

1. Edita y guarda los archivos en la rama `main`.
2. Haz commit y push a GitHub.
3. GitHub Pages publica automáticamente desde la raíz de `main`. La actualización puede tardar unos minutos.

Repositorio: [github.com/Charlea-In/LandPage](https://github.com/Charlea-In/LandPage)
