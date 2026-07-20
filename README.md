# Ruta Cadel — Etapa 1

Sitio web estático preparado para GitHub Pages.

## Archivos

- `index.html`: estructura y contenido.
- `styles.css`: diseño responsive, colores y animaciones.
- `script.js`: menú móvil, animaciones, navegación activa y contadores.
- `assets/`: carpeta preparada para futuras imágenes y videos.

## Cómo verlo

Abrí `index.html` en cualquier navegador.

## Cómo agregar imágenes después

1. Guardá las fotos dentro de `assets/`.
2. En `index.html`, buscá `media-placeholder`.
3. Reemplazá el bloque por:

```html
<img src="assets/nombre-de-la-foto.jpg" alt="Descripción del proyecto">
```

4. Agregá en `styles.css`:

```css
.project-card img {
  width: 100%;
  aspect-ratio: 4 / 3;
  object-fit: cover;
}
```

## Datos ya incorporados

- WhatsApp: 094 210 825
- Instagram: @Rc.RutaCadel
- Base en Maldonado
- Trabajos en todo Uruguay
- Sin dirección física
- Sin formulario ni correo electrónico

## Publicación en GitHub Pages

1. Crear un repositorio.
2. Subir todos los archivos manteniendo la estructura.
3. Ir a `Settings > Pages`.
4. Elegir `Deploy from a branch`.
5. Seleccionar la rama `main` y la carpeta `/root`.
6. Guardar.
