# 🧠 Fundamentos del Deep Learning — NVIDIA DLI (Español)

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-FF6F00?logo=tensorflow&logoColor=white)](https://www.tensorflow.org/)
[![Keras](https://img.shields.io/badge/Keras-API-D00000?logo=keras&logoColor=white)](https://keras.io/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)](https://jupyter.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Notebooks del curso **_Fundamentals of Deep Learning_** del [NVIDIA Deep Learning Institute (DLI)](https://www.nvidia.com/en-us/training/), en su versión en **español**, organizados, limpiados y con la traducción mejorada.

> 📚 Material de estudio personal. Recorre el camino completo: desde el "Hola Mundo" del deep learning (MNIST) hasta **redes convolucionales**, **data augmentation**, **modelos pre-entrenados**, **transfer learning** y **datos de secuencia con LSTM**.

---

## 🗺️ Contenido del curso

| # | Notebook | Tema | Conceptos clave |
|---|----------|------|-----------------|
| 00 | [`00_es_jupyterLab`](notebooks/00_es_jupyterLab.ipynb) | Entorno de trabajo | JupyterLab, celdas, limpiar memoria GPU |
| 01 | [`01_es_mnist`](notebooks/01_es_mnist.ipynb) | Clasificación de imágenes (MNIST) | Redes densas, normalización, one-hot encoding |
| 02 | [`02_es_asl`](notebooks/02_es_asl.ipynb) | Lenguaje de señas (ASL) | Construir tu propia red, preparar datos |
| 03 | [`03_es_asl_cnn`](notebooks/03_es_asl_cnn.ipynb) | Redes Neuronales Convolucionales | `Conv2D`, `BatchNormalization`, `MaxPool2D`, `Dropout` |
| 04a | [`04a_es_augmentation`](notebooks/04a_es_augmentation.ipynb) | Aumento de datos | `ImageDataGenerator`, generalización |
| 04b | [`04b_es_asl_predictions`](notebooks/04b_es_asl_predictions.ipynb) | Despliegue e inferencia | Cargar modelo, predecir sobre imágenes nuevas |
| 05a | [`05a_es_doggy_door`](notebooks/05a_es_doggy_door.ipynb) | Modelos pre-entrenados | VGG16, ImageNet, preprocesamiento |
| 05b | [`05b_es_presidential_doggy_door`](notebooks/05b_es_presidential_doggy_door.ipynb) | Transfer learning | Congelar capas, fine-tuning |
| 06 | [`06_es_headline_generator`](notebooks/06_es_headline_generator.ipynb) | Datos de secuencia | Tokenización, padding, `Embedding`, `LSTM` |
| 07 | [`07_es_assessment`](notebooks/07_es_assessment.ipynb) | Evaluación final | Proyecto integrador + certificado |

---

## 🚀 Cómo ejecutarlo

### Opción A — Google Colab (recomendado, sin instalar nada)
Cada notebook se puede abrir directamente en Colab. Sube el `.ipynb` o usa **File → Open notebook → GitHub** y pega la URL de este repo.

### Opción B — Local

```bash
# 1. Clonar
git clone git@github.com:DavidGantivaC/nvidia-deep-learning.git
cd nvidia-deep-learning

# 2. Entorno virtual
python3 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate

# 3. Dependencias
pip install -r requirements.txt

# 4. Lanzar Jupyter
jupyter lab
```

> 💡 Para acelerar el entrenamiento se recomienda una GPU con CUDA. En CPU también corre, solo más lento.

---

## 📂 Estructura del repo

```
nvidia-deep-learning/
├── notebooks/          # Los 10 notebooks del curso (00 → 07)
├── requirements.txt    # Dependencias de Python
├── .gitignore
├── LICENSE
└── README.md
```

Los notebooks se guardan **sin las salidas de ejecución** (outputs limpios) para que el control de versiones sea ligero y los diffs legibles. Las imágenes de las lecciones quedan incrustadas, así cada notebook es auto-contenido.

---

## ✨ Mejoras respecto al material original

- ✅ Estructura de repositorio ordenada (`notebooks/`).
- ✅ Salidas de ejecución limpiadas → diffs limpios y repo liviano.
- ✅ Correcciones de la traducción automática (typos y enlaces rotos).
- ✅ `requirements.txt`, `.gitignore` y README documentado.

---

## 📝 Créditos

Material didáctico original: **NVIDIA Deep Learning Institute** — _Fundamentals of Deep Learning_.
Este repositorio es una versión personal de estudio, reorganizada y mejorada con fines educativos.

## 📄 Licencia

Código y adaptaciones bajo licencia [MIT](LICENSE). El material didáctico original es propiedad de NVIDIA.
