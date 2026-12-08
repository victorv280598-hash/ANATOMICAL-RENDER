# Anatomical Render

Motor de renderizado MP4 ejecutado en GitHub Actions. Separa el contenido (`config/escenas.json`) del motor (`engine/render.py`).

## Referencia analizada

`30134.mp4`: H.264, 1080×1920, 30 fps, 12.52 s, 377 cuadros; contiene una pista AAC. El fotograma de referencia muestra una ilustración anatómica tipo lámina de atlas: tinta/gravado, acuarela tenue, papel marfil, anotaciones en español y un haz luminoso amarillo-naranja que conecta estructuras visuales y cerebrales.

El repositorio no presupone que el MP4 sea una fuente editable: puede conservarse como referencia o utilizarse como entrada de reproducción/renderizado normalizado. Para generar nuevas escenas se aportan imágenes propias en `assets/`.

## Capacidades

- Renderizar una fuente de video a MP4 normalizado (vertical 9:16, 1080×1920, 30 fps, H.264).
- Construir secuencias de imágenes declaradas en JSON.
- Movimiento Ken Burns por escena: zoom, paneo horizontal y vertical.
- Fundidos de entrada/salida por escena.
- Texto opcional por escena (requiere fuente TrueType).
- Ejecución manual o automática en GitHub Actions.
- Artefacto `render-final` descargable desde la ejecución de Actions.

## Inicio rápido local

Requisitos: Python 3.11+ y FFmpeg/FFprobe instalados.

```bash
python -m pip install -r requirements.txt
python engine/render.py --config config/escenas.json --output output/render_final.mp4
```

Para reproducir/normalizar el video de referencia:

```bash
python engine/render.py --input assets/30134.mp4 --output output/referencia_normalizada.mp4
```

## Configuración JSON

Cada escena usa una imagen en `source`, duración, movimiento y fundidos. Las rutas son relativas a la raíz del repositorio.

```json
{
  "global": {
    "width": 1080,
    "height": 1920,
    "fps": 30,
    "crf": 18,
    "preset": "medium",
    "audio": "none"
  },
  "scenes": [
    {
      "source": "assets/escena-01.jpg",
      "duration": 10,
      "motion": {"zoom_start": 1.0, "zoom_end": 1.12, "pan_x": 0.0, "pan_y": 0.0},
      "fade_in": 0.5,
      "fade_out": 0.5,
      "text": null
    }
  ]
}
```

`pan_x` y `pan_y` van de -1 a 1. `zoom_start`/`zoom_end` deben ser >= 1. `text` admite `value`, `font`, `size`, `color`, `x`, `y`; usa `font: assets/fonts/DejaVuSans.ttf` o una fuente añadida por el usuario.

## GitHub Actions

1. Repositorio: `victorv280598-hash/ANATOMICAL-RENDER`.
2. Añade la imagen de escena en `assets/escena-01.jpg` o el MP4 de referencia en `assets/30134.mp4`.
3. En GitHub: **Actions → Render MP4 → Run workflow**.
4. Elige `mode=video` para normalizar el MP4 o `mode=scenes` para renderizar el JSON.
5. Descarga `render-final` en la sección Artifacts de esa ejecución.

El workflow es manual: no se ejecuta automáticamente al hacer push.

## Limitaciones y control de calidad

- GitHub Actions produce el archivo final como artefacto; no lo publica automáticamente en una URL pública permanente.
- El modo `scenes` requiere imágenes que el usuario aporte. No genera ilustraciones nuevas por sí solo.
- La fidelidad estética depende de las imágenes fuente; el motor aplica movimiento y composición, no reconstruye anatomía ni corrige texto dentro de una imagen.
- El renderizado se valida por existencia, códec, resolución, FPS y duración. La inspección visual final sigue siendo necesaria.
