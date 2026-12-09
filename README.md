# Diagnóstico Financiero de Grupo Bimbo

Diagnóstico y evaluación financiera de Grupo Bimbo durante el periodo 2022-2025.

## 1. Descripción del proyecto

Este proyecto tiene como objetivo analizar y evaluar la situación financiera de *Grupo Bimbo, S.A.B. de C.V.*, durante el periodo 2022-2025, mediante el estudio de sus estados financieros.

Se realiza un análisis de la información financiera para identificar la evolución de la empresa en aspectos como liquidez, endeudamiento, rentabilidad y generación de efectivo.

El proyecto se desarrolla como parte de la formación académica de la Licenciatura en Actuaría y Ciencia de Datos, con aplicación de herramientas de análisis financiero y programación.

## 2. Objetivos específicos

- Organizar y procesar la información financiera de Grupo Bimbo correspondiente a 2022-2025.
- Realizar análisis horizontal y vertical de los estados financieros.
- Calcular indicadores de liquidez y endeudamiento.
- Evaluar los márgenes de rentabilidad y los indicadores ROA y ROE.
- Analizar los flujos de efectivo y la capacidad de generación de recursos.
- Utilizar Python para complementar y verificar los cálculos realizados en Excel.
- Presentar los resultados mediante tablas, gráficas e interpretaciones financieras.

## 3. Estructura del repositorio

El proyecto se organiza de la siguiente manera:

```text
Proyecto_1_Diagnostico_Financiero/
│
├── 01_Fuentes_Oficiales/
│   └── Documentos financieros de Grupo Bimbo
│
├── 02_Datos_Procesados/
│   └── Datos_Financieros_2022_2025.xlsx
│
├── 03_Excel/
│   └── Analisis_Financiero_Grupo_Bimbo.xlsx
│
├── 04_Python/
│   ├── Analisis_Financiero_Grupo_Bimbo.ipynb
│   └── Analisis_Financiero_Grupo_Bimbo.py
│
├── 05_Documentacion/
│   ├── Diagnostico_Financiero_Grupo_Bimbo.docx
│   └── Diagnostico_Financiero_Grupo_Bimbo.pdf
│
└── 06_Resultados_Graficos/
    ├── 01_Evolucion_Ventas.png
    ├── 02_Evolucion_Utilidad_Neta.png
    ├── 03_Activos_Pasivos_Capital.png
    ├── 04_Indicadores_Liquidez.png
    ├── 05_Indicadores_Endeudamiento.png
    ├── 06_Margenes_Rentabilidad.png
    ├── 07_Flujos_Efectivo.png
    └── 08_Rendimiento_Financiero.png
```

## 4. Herramientas y requisitos del entorno

Para desarrollar el proyecto se utilizaron las siguientes herramientas:

| Herramienta | Función |
|---|---|
| Microsoft Excel | Organización de datos, cálculos financieros y elaboración de gráficas |
| Python | Procesamiento de datos y cálculo de indicadores |
| Google Colab | Entorno en línea para ejecutar el código Python |
| GitHub | Almacenamiento y documentación del proyecto |

### Bibliotecas de Python

- **Pandas:** lectura, organización y manipulación de datos financieros.
- **NumPy:** operaciones numéricas y cálculos.
- **Openpyxl:** lectura de archivos de Excel en formato `.xlsx` mediante Pandas.

El entorno de ejecución utilizado es Google Colab, que proporciona Python y permite utilizar las bibliotecas necesarias sin requerir una instalación local.

Para consultar las versiones utilizadas, se puede ejecutar:

```python
import sys
import pandas as pd
import numpy as np
import openpyxl

print("Versión de Python:", sys.version)
print("Versión de Pandas:", pd.__version__)
print("Versión de NumPy:", np.__version__)
print("Versión de Openpyxl:", openpyxl.__version__)
```

## 5. Archivos de Python

Se incluyen dos versiones del código:

- **Archivo `.ipynb`:** cuaderno documentado de Google Colab. Contiene títulos, explicaciones, bloques de código y resultados de los cálculos.
- **Archivo `.py`:** archivo de código fuente que contiene las instrucciones de programación organizadas por secciones, sin las explicaciones del cuaderno.

Ambos archivos están preparados para ejecutarse mediante Google Colab. El cuaderno `.ipynb` permite visualizar las explicaciones, el código y los resultados por secciones, mientras que el archivo `.py` contiene el código fuente organizado para su ejecución desde una celda de Colab.

## 6. Instrucciones para ejecutar el proyecto

Los archivos de Python del proyecto pueden ejecutarse mediante Google Colab, utilizando los archivos `.ipynb` o `.py`. No es necesario instalar Python ni utilizar otro entorno de programación.

**Enlace al cuaderno de Google Colab:**

[Consultar y ejecutar el proyecto en Google Colab](https://colab.research.google.com/drive/1bfjwGK6y6eaRayog09JAA8SAFUy2DZlK?usp=sharing)

### 6.1 Ejecución del archivo Jupyter Notebook (.ipynb)

1. Abrir el enlace de Google Colab proporcionado en el proyecto.
2. Abrir el notebook `Analisis_Financiero_Grupo_Bimbo.ipynb`.
3. Ejecutar las celdas en orden, desde el inicio hasta el final.
4. Cuando el programa lo solicite, cargar el archivo `Datos_Financieros_2022_2025.xlsx`.
5. Esperar a que finalice el procesamiento y consultar los resultados generados.

### 6.2 Ejecución del archivo Python (.py)

1. Ingresar a [Google Colab](https://colab.research.google.com/).
2. Abrir el panel de archivos y cargar `Analisis_Financiero_Grupo_Bimbo.py`.
3. Abrir una nueva celda de código y ejecutar el siguiente comando:

```python
%run /content/Analisis_Financiero_Grupo_Bimbo.py
```

4. Cuando el programa lo solicite, cargar el archivo `Datos_Financieros_2022_2025.xlsx`.
5. Esperar a que termine la ejecución y revisar los resultados.

**Nota:** En ambos casos se requiere cargar el archivo de datos financieros cada vez que se inicie una nueva sesión de Google Colab.

## 7. Resultados del proyecto

Los resultados del análisis incluyen:

- Evolución de ventas y utilidad neta.
- Comportamiento de activos, pasivos y capital contable.
- Indicadores de liquidez.
- Indicadores de endeudamiento.
- Márgenes de rentabilidad y rendimiento financiero.
- Análisis de flujos de efectivo.
- Indicadores de generación de efectivo.

Los archivos de Excel se encuentran organizados de la siguiente manera:

- `Datos_Financieros_2022_2025.xlsx`: contiene la información financiera recopilada y organizada para el periodo de estudio.
- `Analisis_Financiero_Grupo_Bimbo.xlsx`: contiene los cálculos, análisis horizontal y vertical, indicadores financieros y gráficas del proyecto.

Las gráficas individuales también se encuentran disponibles en la carpeta `06_Resultados_Graficos`.

## 8. Fuentes de información

La información financiera utilizada se obtuvo de los informes y estados financieros publicados por Grupo Bimbo.

**Portal oficial de informes anuales:**

https://www.grupobimbo.com/es/inversionistas/reportes/informes-anuales

## 9. Autoría

Proyecto académico desarrollado para la evaluación de la situación financiera de Grupo Bimbo, S.A.B. de C.V., durante el periodo 2022-2025.

Licenciatura en Actuaría y Ciencia de Datos.
Universidad Michoacana de San Nicolás de Hidalgo.
