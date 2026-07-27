# Plantilla web 360º para concesionarios — b-dev

Landing de muestra premium para webs de venta de coches. El coche 3D real (WebGL)
ocupa toda la pantalla y **gira con el scroll**, mientras el texto y los paneles
flotan por encima (estilo *peachworlds*). Incluye configurador de color en vivo,
ficha de la gama con animación y vídeo del coche rodando.

**Demo en vivo:** https://b-dev.es/plantilla-coches/

## Qué lleva

- Coche 3D (Three.js) a pantalla completa, iluminación de plató con neón y bloom.
- Cámara que vuela alrededor del coche guiada por el scroll de toda la página.
- Configurador: los *swatches* repintan la carrocería del coche al instante.
- Sección "La gama" con revelado escalonado y contador de potencia.
- Vídeo del coche en bucle (nunca se congela).
- Scroll suave (Lenis), viñeta + grano de película, respaldo a imagen si no hay WebGL.

## Cómo montar un cliente nuevo

1. Sustituir los assets (mismos nombres) en `assets/`:
   - `coche.glb` — modelo 3D del coche (glb comprimido con meshopt).
   - `intro-cine.mp4` — vídeo del coche rodando (sección Vídeo).
   - `frames/f009.webp` — imagen de respaldo (si el navegador no tiene WebGL).
2. Editar textos, marca, teléfono y colores directamente en `index.html`.

Modelo 3D con licencia CC0. Three.js y Lenis se cargan desde CDN.

---
Hecho por [b-dev.es](https://b-dev.es) · webs premium para pymes.
