# Clasificación de sonidos ambientales mediante Deep Learning

## Descripción

Proyecto de clasificación multiclase de sonidos ambientales mediante redes neuronales convolucionales (CNN), arquitecturas residuales y transferencia de aprendizaje.

Se comparan tres modelos:

- **T1 — Bat2Web:** CNN ligera adaptada para la clasificación de espectrogramas.
- **T2 — ResNet personalizada:** arquitectura convolucional con bloques residuales implementados en PyTorch.
- **T3 — ResNet34 ESC-50:** modelo preentrenado para sonidos ambientales, adaptado mediante transferencia de aprendizaje y fine-tuning.

El proyecto utiliza UrbanSound8K como conjunto de datos experimental. Este conjunto permite desarrollar y evaluar el pipeline de clasificación, aunque no contiene llamadas de ecolocalización de murciélagos.

## Dataset

Se utilizaron 8,732 espectrogramas en formato PNG, correspondientes a diez clases de sonidos ambientales:

- air_conditioner
- car_horn
- children_playing
- dog_bark
- drilling
- engine_idling
- gun_shot
- jackhammer
- siren
- street_music

La partición experimental respeta los folds oficiales:

- Entrenamiento: folds 1–8.
- Validación: fold 9.
- Prueba: fold 10.

**Fuente y descarga:** [Agregar aquí el enlace de descarga del conjunto de datos y la procedencia de los espectrogramas].

Los archivos originales del dataset no se incluyen en este repositorio. Consulta las instrucciones de preparación antes de ejecutar la notebook.

## Arquitecturas

| Modelo | Parámetros totales | Parámetros entrenables |
|---|---:|---:|
| Bat2Web | 186,466 | 186,466 |
| ResNet personalizada | 701,578 | 701,578 |
| ResNet34 ESC-50 | 21,283,530 | 19,941,898* |

*En T3 se entrenó inicialmente solo la cabeza clasificadora (5,130 parámetros); posteriormente se descongelaron `layer3`, `layer4` y la cabeza.

## Resultados principales

| Modelo | Exactitud de prueba | F1 macro |
|---|---:|---:|
| Bat2Web | 0.7276 | 0.7445 |
| ResNet personalizada | 0.7145 | 0.7247 |
| ResNet34 ESC-50 | 0.8387 | 0.8446 |

Las métricas se calcularon sobre el fold 10. Se incluyen métricas macro para considerar el desempeño entre clases con diferentes cantidades de ejemplos.

## Estructura del repositorio

```text
clasificacion-audio-deep-learning/
├── README.md
├── notebooks/
│   └── ClasificadorAudio_final.ipynb
├── presentacion/
│   └── Presentacion_final_clasificacion_audio.pptx
├── resultados/
│   ├── comparacion.csv
│   ├── curvas_aprendizaje.png
│   └── matrices_confusion.png
├── modelos/
└── requirements.txt
```

## Requisitos

- Python 3.10 (entorno utilizado en el proyecto; verificar compatibilidad de las dependencias).
- PyTorch con soporte CUDA compatible con el equipo, si se desea entrenar en GPU.
- Jupyter Notebook.
- NumPy, pandas, Matplotlib, Seaborn, scikit-learn, Pillow, SciPy, Optuna, Hugging Face Hub y safetensors.

## Reproducción

1. Clonar o descargar este repositorio.
2. Descargar y preparar el dataset según su fuente original.
3. Instalar las dependencias indicadas en `requirements.txt`.
4. Abrir la notebook ubicada en `notebooks/`.
5. Configurar la variable `RUTA_DATOS` para apuntar a la carpeta que contiene `UrbanSound8K.csv` y los folds con los espectrogramas PNG.
6. Ejecutar las celdas en orden.

El modelo T3 descarga su arquitectura y pesos preentrenados desde el repositorio de Hugging Face indicado en la notebook.

## Limitaciones

- UrbanSound8K contiene sonidos ambientales y no llamadas de ecolocalización de murciélagos.
- La representación de entrada de T3 se reconstruye aproximadamente a partir de imágenes PNG coloreadas con la paleta magma.
- Los resultados no deben interpretarse como evidencia de desempeño sobre especies de murciélagos.
- Se requiere validación posterior con grabaciones bioacústicas específicas.

## Autoría

- Autor: [César Mauricio Ocampo Ramírez]
- Institución: [Universidad Autónoma del Estado de Morelos]
- Asignatura: Redes Neuronales y Aprendizaje Profundo
- Año: 2026

## Presentación

La presentación final se encuentra en la carpeta `presentacion/`.
