# Vapen i kameran

Ett spel i webbläsaren där jätteinsekter kryper runt i ditt riktiga rum och du skjuter dem med mobilkameran.

- Tre vapen: automatkarbin, pistol och granatkastare, plus flashbang
- Spindlar, skalbaggar och getingar i vågor, med spindeldrottningen och jätteskorpionen som bossar
- Rummet mäts upp direkt i telefonen. Kamerabilden sparas inte.

## Starta

Öppna sidan i Safari eller Chrome på mobilen och tillåt kamera och rörelsesensor. Sidan måste ligga på https, till exempel GitHub Pages.

## Innehåll

- `index.html`: spelet
- `fps*.json`, `bug_*.json`: 3D-modellerna
- `depth*`: avståndsmätningen
- `modeller/`: sidor där man kan snurra på pistolen, automatkarbinen, flashbangen och insekterna

## Använder

[three.js](https://threejs.org) (MIT), [ONNX Runtime Web](https://github.com/microsoft/onnxruntime) (MIT) och [Depth Anything V2 Small](https://github.com/DepthAnything/Depth-Anything-V2) (Apache 2.0).
