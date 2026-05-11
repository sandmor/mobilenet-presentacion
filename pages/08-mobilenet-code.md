---
layout: default
---

# Implementando MobileNet: Transfer Learning

<div class="h-full flex flex-col justify-center">

Teniendo en cuenta todo lo anterior y la arquitectura de MobileNetV1, entrenamos un modelo que diferencia entre diferentes tipos de flores.

<div class="text-[0.95em] mt-6 mb-12 grid grid-cols-2 gap-x-8 gap-y-4">
<div>

- **Transfer Learning:** Aprovechamos los pesos preentrenados del modelo base, alimentado originalmente con ImageNet.
- **Base congelada:** El cuerpo (`trainable = False`) mantiene la extracción de características intacta.

</div>
<div>

- **Cambio de cabeza:** Removemos el clasificador original (`include_top=False`) y agregamos una red densa adaptada a $5$ clases.
- **Regularización y Pooling:** Usamos *Global Average Pooling* para aplanar características y *Dropout* para evitar overfitting.

</div>
</div>

<div class="flex justify-center w-full mt-4">
  <TransferLearningViz />
</div>

</div>