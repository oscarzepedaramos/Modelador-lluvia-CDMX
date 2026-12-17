# Lluvia sobre la Cuenca de México

Prototipo educativo del Centro de Gestión Integral de Riesgos (SGIRPC CDMX).
Mapa 3D del relieve de la Cuenca de México: mantén presionado para formar una nube y suelta para que llueva.

- Página estática: no necesita servidor ni base de datos.
- Funciona sin internet: la librería three.js (licencia MIT) va incluida en `lib/`.
- Relieve: Terrain Tiles de AWS (datos abiertos), malla de 256 × 256 celdas (≈246 m).
- La simulación de agua está simplificada y la lluvia exagerada con fines didácticos; no es un modelo hidráulico.

Para probarla en una computadora sin internet, abre una terminal en esta carpeta y ejecuta `python3 -m http.server`, luego entra a http://localhost:8000
