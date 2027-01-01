# Scanner 3D

Página que passa a imagem da câmara a uma nuvem de pontos 3D, no próprio telemóvel.

- Abre a página no Chrome do Android: https://sukupirastore.github.io/scanner-3d/
- Na primeira vez, a página pede o ficheiro da IA de profundidade (Depth Anything v2 small, `model_quantized.onnx`).
- "Câmara com os sensores (AR)" usa o ARCore do telemóvel para dar posições reais em metros.
- "Guardar" exporta um ZIP com GLB e PLY para o Blender.
