# ECEN753 · Visión artificial en el navegador

Páginas docentes del curso **ECEN753 — Inteligencia Artificial Aplicada** (Diplomado en IA para la
Dirección Estratégica, UNAB). Todo el cómputo ocurre en el navegador de quien abre la página:
ninguna imagen se envía a un servidor.

| Página | Dirección | Qué hace |
|---|---|---|
| Detector de objetos | `/` | Detecta 80 categorías de objetos en una foto o con la cámara, con un dial de confianza |
| Reproductor de modelos | `/reproductor/?modelo=<dirección>` | Corre un modelo entrenado con Teachable Machine a partir de su dirección |

## Créditos y licencias

- Modelo `yolo11n.onnx`: Ultralytics, licencia **AGPL-3.0** (https://github.com/ultralytics/ultralytics).
- Motor ONNX Runtime Web 1.31.1: licencia **MIT** (https://onnxruntime.ai/).
- Reproductor: librerías `@teachablemachine/image` y TensorFlow.js (Apache-2.0) y `qrcode-generator` (MIT),
  cargadas desde jsDelivr.

Uso docente. No alojado con fines comerciales.
