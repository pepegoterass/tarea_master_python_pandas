# 📊 Análisis de Datos de Empleo - Madrid

## 📋 Descripción del Proyecto

Este proyecto consiste en un análisis comprehensivo de datos de inscripciones de desempleados en Madrid, desarrollado como parte de una tarea académica de programación en Python. El proyecto incluye implementaciones tanto en Python puro como usando pandas, junto con visualizaciones avanzadas y análisis estadísticos.

## 🎯 Objetivos

- **Procesamiento de datos**: Cargar y limpiar datasets de inscripciones de empleo
- **Análisis temporal**: Estudiar patrones estacionales y tendencias anuales
- **Análisis demográfico**: Examinar distribuciones por edad, género y distrito
- **Visualización**: Crear gráficos informativos (barras, sectores, distribuciones)
- **Calidad de datos**: Evaluar completitud, consistencia y detectar valores atípicos
- **Insights estratégicos**: Extraer conclusiones para la toma de decisiones

## 📁 Estructura del Proyecto

```
tarea_final/
├── 01_python.ipynb           # Implementación en Python puro
├── 02_pandas.ipynb           # Implementación con pandas
├── testing.py                # Módulo de pruebas automatizadas
├── inscritos*.csv           # Datasets de prueba y completos
├── reports/                 # Informes ejecutivos generados
│   ├── informe_ejecutivo_*.html
│   ├── metadata_analisis_*.json
│   └── resumen_datos_*.json
└── README.md               # Este archivo
```

## 🛠️ Tecnologías Utilizadas

- **Python 3.x**: Lenguaje principal
- **pandas**: Manipulación y análisis de datos
- **matplotlib**: Visualización de datos
- **numpy**: Cálculos numéricos
- **seaborn**: Visualizaciones estadísticas avanzadas
- **scipy**: Análisis estadístico
- **Jupyter Notebooks**: Desarrollo interactivo

## 📊 Funcionalidades Principales

### 01_python.ipynb - Implementación Python Puro
- `gen_sample()`: Generación de muestras de datos
- `str2int()`, `str2dt()`, `str2ym()`: Conversiones de tipos
- `add_row()`: Adición de registros
- `load_employment()`: Carga de datos CSV
- `mean_age_by_district()`: Edad promedio por distrito
- `year_month_data()`: Datos por año y mes
- `sum_by_month_year()`: Agregaciones temporales
- `max_requests()`: Máximos de solicitudes
- `by_quarters()`: Análisis trimestral

### 02_pandas.ipynb - Implementación con Pandas
- `load_dataframe()`: Carga optimizada con pandas
- `reduce_cols()`: Selección de columnas relevantes
- `filter_year()`: Filtrado por año
- `by_month()`: Agregación mensual ordenada
- `show_by_month()`: Gráfico de barras mensual
- `show_district()`: Gráfico de sectores por distrito

### Análisis Avanzado
- **Estadísticas descriptivas**: Media, mediana, moda, dispersión
- **Análisis de calidad**: Valores faltantes, duplicados, outliers
- **Visualizaciones profesionales**: Dashboards y heatmaps
- **Insights estratégicos**: Patrones estacionales y recomendaciones
- **Informes ejecutivos**: Documentación HTML automática

## 🚀 Instalación y Uso

### Prerrequisitos
```bash
pip install pandas matplotlib numpy seaborn scipy jupyter
```

### Ejecución
1. Clona el repositorio:
```bash
git clone https://github.com/pepegoterass/tarea_master_python_pandas.git
cd tarea_master_python_pandas
```

2. Inicia Jupyter Notebook:
```bash
jupyter notebook
```

3. Abre y ejecuta los notebooks:
   - `01_python.ipynb` para la implementación en Python puro
   - `02_pandas.ipynb` para la implementación con pandas

### Ejemplo de Uso
```python
# Cargar y analizar datos
data_frame = load_dataframe("inscritos.csv")
df_2022 = filter_year(data_frame, 2022)
monthly_stats = by_month(df_2022)

# Generar visualizaciones
show_by_month("inscritos.csv", 2023)
show_district("inscritos.csv", 2022)
```

## 📈 Resultados y Visualizaciones

El proyecto genera múltiples tipos de análisis:

- **Gráficos temporales**: Evolución mensual y anual de inscripciones
- **Distribuciones demográficas**: Edad, género, nacionalidad
- **Análisis geográfico**: Concentración por distritos de Madrid
- **Matrices de correlación**: Relaciones entre variables
- **Dashboards interactivos**: Resúmenes visuales comprehensivos

## 📋 Testing y Calidad

- **Pruebas automatizadas**: Módulo `testing.py` con validaciones
- **Type hints**: Anotaciones completas de tipos
- **Docstrings**: Documentación detallada en inglés con ejemplos
- **Análisis de calidad**: Detección automática de problemas en datos

## 📄 Documentación

Cada función incluye:
- **Parameters**: Descripción detallada de parámetros
- **Returns**: Especificación de valores de retorno  
- **Examples**: Ejemplos ejecutables con doctest

## 🎓 Contexto Académico

Este proyecto fue desarrollado como tarea final del curso de programación Python, demostrando:
- Manipulación avanzada de datos
- Implementación de algoritmos en Python puro y pandas
- Visualización de datos profesional
- Análisis estadístico comprehensivo
- Documentación técnica de calidad

## 👨‍💻 Autor

**Héctor Madrigal Rodríguez**
- Universidad Complutense de Madrid
- Máster en [Nombre del programa]

## 📜 Declaración de Autoría

Este trabajo es resultado de mi trabajo intelectual personal y creativo, elaborado de acuerdo con los principios éticos y normas de integridad de la Universidad Complutense de Madrid.

## 🔗 Enlaces Útiles

- [Pandas Documentation](https://pandas.pydata.org/docs/)
- [Matplotlib Gallery](https://matplotlib.org/stable/gallery/index.html)
- [Jupyter Notebook](https://jupyter.org/)

---

⭐ **¡Dale una estrella si este proyecto te fue útil!** ⭐