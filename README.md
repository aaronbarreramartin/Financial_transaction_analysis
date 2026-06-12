# 📊 Financial Transactions Analysis

Análisis exploratorio de transacciones financieras personales mediante técnicas de análisis de datos y estadística inferencial.

Este proyecto recorre todo el flujo de trabajo de un análisis de datos real: extracción desde fuentes heterogéneas, limpieza y transformación de datos, integración de datasets, análisis exploratorio y aplicación de técnicas estadísticas para identificar patrones financieros.

---

## Motivación

Los bancos suelen proporcionar información financiera en formatos diferentes y poco preparados para el análisis.

El objetivo de este proyecto es construir una pipeline que permita:

- Extraer información desde distintas fuentes.
- Unificar estructuras de datos incompatibles.
- Analizar hábitos de gasto e ingreso.
- Obtener conclusiones respaldadas por evidencia estadística.

---

## Habilidades demostradas

- Extracción de datos desde PDF mediante `pdfplumber`.
- Lectura y transformación de datos desde Excel.
- Limpieza y normalización de datos.
- Integración de múltiples fuentes de información.
- Análisis exploratorio de datos (EDA).
- Visualización de datos con `matplotlib`.
- Estadística inferencial aplicada a datos reales.
- Comunicación de resultados mediante notebooks.

---

## Flujo de trabajo

### 1. Extracción de datos

Los movimientos se obtienen desde dos fuentes distintas:

- Archivo Excel exportado desde ING.
- Extracto bancario en PDF exportado desde OpenBank.

Para OpenBank se reconstruyen las tablas a partir de las coordenadas extraídas con `pdfplumber`, ya que el documento no proporciona una estructura tabular directamente utilizable.

### 2. Preprocesado

- Eliminación de columnas irrelevantes.
- Conversión de fechas.
- Normalización de nombres de columnas.
- Homogeneización de formatos monetarios.
- Corrección de inconsistencias entre entidades.

### 3. Integración

Los movimientos de ambas cuentas se transforman a una estructura común y se combinan en un único DataFrame para su análisis.

### 4. Análisis exploratorio

Se estudian:

- Evolución temporal del saldo.
- Distribución de importes.
- Gastos e ingresos por mes.
- Patrones según día de la semana.
- Comportamiento de los movimientos diarios.

### 5. Análisis estadístico

Se aplican diversas técnicas para contrastar hipótesis sobre los datos:

- Test de Mann–Whitney U.
- QQ-Plots.
- Estudio de asimetría y curtosis.
- Intervalos de confianza para la media.

---

## Resultados principales

- Los importes de los ingresos tienden a ser significativamente mayores que los de los gastos (Mann–Whitney U, p < 0.05).
- El importe diario de los movimientos presenta una distribución aproximadamente normal.
- Los lunes concentran el mayor nivel de gasto.
- Los fines de semana muestran una actividad significativamente menor.
- Abril fue el mes con peor ratio gasto/ingreso.

---

## Tecnologías utilizadas

| Tecnología | Uso |
|------------|-----|
| Python | Desarrollo general |
| pandas | Manipulación de datos |
| matplotlib | Visualización |
| pdfplumber | Extracción de datos desde PDF |
| scipy | Estadística inferencial |

---

## Estructura del proyecto

```text
📁 proyecto
├── Analisis_financiero.ipynb
├── README.md
└── gráficas/
```

---

## Reproducibilidad

Los datos bancarios originales no se incluyen en el repositorio por motivos de privacidad.

Para ejecutar el notebook con tus propios datos será necesario adaptar las rutas de entrada y el formato de los extractos bancarios utilizados.

---

## Posibles mejoras futuras

- Clasificación automática de gastos por categorías.
- Dashboard interactivo con Plotly o Streamlit.
- Detección de anomalías en movimientos financieros.
- Predicción de gasto futuro mediante modelos de series temporales.
- Automatización completa del pipeline de análisis.

---

## Autor

Aaron Barrera

Proyecto personal realizado con fines de aprendizaje en análisis de datos, estadística aplicada y procesamiento de datos.