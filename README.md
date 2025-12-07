
---

# Informe de Ingeniería de Datos: Dataset Orquídeas v1.0

**Fecha:** 06/12/2023  
**Responsable:** [Tu Nombre/Equipo]  
**Origen de Datos:** Kaggle (Mexwell - Orchid Flower Dataset)  
**Objetivo:** Preparar un set de datos de imágenes estáticas para entrenamiento de modelos de clasificación y posterior despliegue en video móvil.

## 1. Resumen del Dataset (Raw)
El dataset original fue ingerido con la siguiente estructura y características preliminares:
*   **Formato de entrada:** Imágenes RGB (`.jpg`, `.jpeg`).
*   **Estructura de directorios:** Agrupación por carpetas de clase (`train/n0000`, `train/n0001`...).
*   **Volumen estimado:** ~3,500 imágenes distribuidas en 52 clases.
*   **Problemas detectados en origen:**
    *   Presencia de artefactos de sistema de archivos (`__MACOSX`, `.DS_Store`).
    *   Nomenclatura de archivos inconsistente y caracteres no-ASCII.
    *   Ausencia de metadatos de mapeo (ID de carpeta `n0000` a Nombre Científico).

## 2. Entorno de Reproducibilidad
Para replicar el proceso de limpieza y auditoría, se requiere el siguiente stack tecnológico:

*   **Python Version:** 3.9+
*   **Dependencias:**
    ```txt
    pandas>=1.3.0
    Pillow>=9.0.0
    tqdm>=4.60.0
    fastdup>=0.1  (Opcional para deduplicación avanzada)
    opencv-python (Para cv2)
    ```
*   **Script de ejecución:** `audit_dataset.ipynb`

## 3. Pipeline de Preprocesamiento (Data Cleaning)
Se aplicaron las siguientes transformaciones secuenciales a los datos crudos para generar la versión `v1_cleaned`:

### 3.1. Sanitización del Sistema de Archivos
*   **Acción:** Eliminación recursiva de directorios `__MACOSX` y archivos ocultos `.DS_Store`.
*   **Justificación:** Estos archivos generan errores de I/O durante la carga en frameworks de Deep Learning (PyTorch/TensorFlow) y no aportan información visual.

### 3.2. Normalización de Nombres (Standardization)
*   **Acción:** Renombrado masivo de archivos siguiendo el patrón `[ID_CLASE]_[INDICE].jpg` (ej. `n0000_0045.jpg`).
*   **Justificación:** Se detectaron caracteres corruptos/tailandeses en los nombres originales. La normalización asegura compatibilidad en sistemas Linux/Windows y trazabilidad de errores.

### 3.3. Auditoría de Integridad (Quality Gate)
*   **Acción:** Verificación de headers de imagen mediante `PIL.Image.verify()`.
*   **Criterio de rechazo:** Imágenes truncadas, corruptas o con formatos no soportados (distintos a JPG/PNG/BMP).
*   **Resultado:** Se generó un log de archivos corruptos (`corrupt_files_log.txt`) para su exclusión del entrenamiento.

## 4. Análisis Exploratorio de Datos (EDA) Preliminar
*Resultados basados en la ejecución del script de auditoría:*

*   **Balance de Clases:** [Pendiente de ejecución del script]. Se analizará la desviación estándar del conteo de imágenes por clase.
    *   *Umbral de riesgo:* Clases con < 50 imágenes requerirán Augmentation sintética agresiva.
*   **Duplicados:** Se utiliza el algoritmo de `fastdup` para identificar "Exact Duplicates" y "Near Duplicates" (similitud > 0.9). Esto previene el *Data Leakage* entre Train y Validation.

## 5. Limitaciones y Deuda Técnica
Actualmente, el proyecto enfrenta los siguientes bloqueos de datos que deben resolverse antes del modelado:

1.  **Falta de Mapeo Semántico (Crítico):**
    *   Las clases `n0000` - `n0051` carecen de etiqueta legible (Nombre de la especie).
    *   *Acción requerida:* Creación manual o scraping de un diccionario `class_mapping.csv`.
2.  **Domain Gap (Estático vs. Video):**
    *   El dataset es estático. El objetivo es video.
    *   *Acción requerida:* Aplicar transformaciones de `Albumentations` (Motion Blur, ISO Noise) en la fase de entrenamiento (Paso 2 del Plan Maestro).

---
