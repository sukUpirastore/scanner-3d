# Scanner 3D

Página que passa a imagem da câmara a uma nuvem de pontos 3D, no próprio telemóvel.

- Abre a página no Chrome do Android: https://sukupirastore.github.io/scanner-3d/
- Na primeira vez, a página pede o ficheiro da IA de profundidade (Depth Anything v2 small, `model_quantized.onnx`).
- "Scanear" usa o ARCore do telemóvel, com posições reais em metros. Modo objeto: anda devagar à volta. Modo divisão: fica no meio e roda sobre ti, e aponta para o teto e para o chão. A página guarda as vistas sozinha.
- "Guardar" exporta um ZIP com GLB e PLY para o Blender.
