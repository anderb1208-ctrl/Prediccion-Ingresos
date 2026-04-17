# Predicción de Ingresos con Machine Learning — Adult Dataset

Modelo de clasificación binaria que predice si una persona gana más o menos de 50K dólares anuales, entrenado con el dataset Adult (UCI). Incluye una interfaz interactiva construida con Gradio para hacer predicciones en tiempo real.

---

## Descripción del proyecto

El proyecto toma datos socioeconómicos de una persona (edad, ocupación, nivel educativo, horas trabajadas, entre otros) y predice su rango de ingresos anuales. Utiliza un modelo Random Forest entrenado sobre el clásico Adult Census Dataset del repositorio UCI Machine Learning.

El objetivo fue aplicar un flujo completo de ciencia de datos: carga de datos, limpieza, preprocesamiento, entrenamiento, evaluación con métricas y despliegue de una interfaz funcional.

---

## Resultados del modelo

| Métrica   | Valor  |
|-----------|--------|
| Accuracy  | 84.75% |
| Precision | 72.53% |
| Recall    | 63.63% |
| F1-Score  | 67.79% |

---

## Tecnologías utilizadas

- Python
- Pandas y NumPy — carga y manipulación de datos
- Scikit-learn — preprocesamiento, entrenamiento y evaluación
- Seaborn y Matplotlib — visualización de la matriz de confusión
- Gradio — interfaz interactiva para predicciones

---

## Dataset

**Adult Census Income Dataset** — UCI Machine Learning Repository  
Fuente: https://archive.ics.uci.edu/ml/datasets/adult  
Registros: ~48.000 personas. Variables: edad, educación, ocupación, estado civil, horas semanales, capital, país de origen, entre otras.

---

## Estructura del proyecto

```
├── Proyecto_Prediccion_Ingresos_Adult.ipynb   # Notebook principal
└── README.md
```

---

## Cómo ejecutar

1. Clona el repositorio:
```bash
git clone https://github.com/tu-usuario/prediccion-ingresos-adult.git
cd prediccion-ingresos-adult
```

2. Instala las dependencias:
```bash
pip install pandas numpy scikit-learn seaborn matplotlib gradio
```

3. Abre y ejecuta el notebook:
```bash
jupyter notebook Proyecto_Prediccion_Ingresos_Adult.ipynb
```

4. Al ejecutar la última celda, Gradio genera un enlace público para usar la interfaz desde el navegador.

---

## Interfaz interactiva

La interfaz construida con Gradio permite ingresar los datos de una persona (edad, nivel educativo, ocupación, horas por semana, etc.) y obtener la predicción instantáneamente: **"Gana más de 50K"** o **"Gana 50K o menos"**.

---

## Flujo del proyecto

1. Carga del dataset directamente desde la URL de UCI
2. Limpieza de valores nulos y eliminación de columnas redundantes
3. Codificación de variables categóricas con `LabelEncoder`
4. Normalización con `StandardScaler`
5. División en conjuntos de entrenamiento (70%) y prueba (30%)
6. Entrenamiento con `RandomForestClassifier` (100 árboles)
7. Evaluación con accuracy, precision, recall y F1-score
8. Visualización de la matriz de confusión
9. Despliegue de interfaz interactiva con Gradio

---

## Autor

[Tu nombre]  
[Tu LinkedIn o correo] 
