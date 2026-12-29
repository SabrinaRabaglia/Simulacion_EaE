# Simulación de Viajes Lyft — Modelado Estadístico y Ajuste de Distribuciones

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![Google Colab](https://img.shields.io/badge/Google%20Colab-Notebook-F9AB00?logo=googlecolab&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-2.2.3-150458?logo=pandas&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-Stats-8CAAE6?logo=scipy&logoColor=white)
![Statsmodels](https://img.shields.io/badge/Statsmodels-OLS-4C72B0)

Análisis exploratorio de datos (EDA), modelado probabilístico y generación estocástica de variables para un sistema de simulación de viajes urbanos basado en datos reales de **Lyft**.

Este repositorio corresponde al **Trabajo Práctico N.º 4 (TP4) — Grupo 6** de la asignatura **Simulación** (UTN FRBA), enfocado en transformar un dataset masivo de viajes en funciones de densidad de probabilidad (FDP) validadas y generadores de muestras sintéticas listos para alimentar modelos de simulación por eventos.

---

## Tabla de Contenidos

- [Descripción del Proyecto](#-descripción-del-proyecto)
- [Flujo de Trabajo y Metodología](#-flujo-de-trabajo-y-metodología)
- [Variables Modeladas y Resultados](#-variables-modeladas-y-resultados)
- [Decisiones Técnicas Destacadas](#-decisiones-técnicas-destacadas)
- [Stack Tecnológico](#-stack-tecnológico)
- [Estructura del Repositorio](#-estructura-del-repositorio)
- [Cómo Ejecutar el Proyecto](#-cómo-ejecutar-el-proyecto)
- [Contexto Académico y Autoría](#-contexto-académico-y-autoría)

---

## Descripción del Proyecto

En proyectos de simulación de sistemas de transporte y movilidad urbana, la calidad de las conclusiones depende directamente de la fidelidad estadística de las variables de entrada. En este trabajo se parte de un dataset empírico de **693.071 viajes** (`dataset-uber_lyft.csv`) con **57 atributos** (temporales, geográficos, tarifarios y meteorológicos) para:

1. **Depurar y segmentar** el universo de análisis sobre viajes estándar de **Lyft** sin tarifa dinámica (`surge_multiplier == 1.0`).
2. **Evaluar relaciones estructurales** mediante regresión lineal ordinaria (`OLS`) entre tarifa y distancia, modelando la componente aleatoria sobre los residuos.
3. **Ajustar y comparar distribuciones teóricas** (FDP) utilizando criterios de información (`AIC`, `BIC`), error cuadrático (`SSE`) y bondad de ajuste (`Kolmogorov-Smirnov`, `QQ-plots`).
4. **Construir generadores estocásticos reproducibles** (`SEED = 42`) capaces de simular **31.000 viajes** por corrida bajo distintos escenarios de demanda.

---

## Flujo de Trabajo y Metodología

```text
dataset-uber_lyft.csv (693.071 × 57)
        │
        ▼
[1. EDA y Limpieza] ──► Filtrado Lyft (307.408) y categoría estándar sin surge
        │
        ▼
[2. Modelado Estadístico]
   ├── Regresión Lineal OLS (price ~ distance) + FDP de residuos
   ├── Ajuste de FDPs con Fitter (AIC / BIC / SSE / KS)
   └── Validación visual (Histogramas, Boxplots, QQ-Plots)
        │
        ▼
[3. Generación Estocástica (n = 31.000)]
   ├── Intervalo entre arribos (3 escenarios de demanda)
   ├── Distancia (paramétrica Weibull / bootstrap empírico)
   ├── Duración de viaje (velocidad urbana estocástica)
   ├── Tarifa (Johnson SB)
   └── Tiempo de búsqueda (Gamma / Lognormal por momentos)
```

---

## Variables Modeladas y Resultados

| Variable                               | Enfoque / Modelo                                                                                         | Familia / Parámetros Clave                                                                      | Validación y Notas                                                                                                                                                       |
| :------------------------------------- | :------------------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Intervalo entre Arribos (`IA`)**     | Proceso exponencial paramétrico (`sortear_IA`)                                                           | Exponencial con media base `2,5 min`                                                            | Evaluado en 3 escenarios: **Actual** (`1.0`, media muestral `2,48 min`), **Peor +30%** (`1.3`, `1,94 min`) y **Mejor -30%** (`0.7`, `3,59 min`).                         |
| **Distancia (`distance`)**             | Ajuste con `Fitter` restringido a soporte positivo + selector paramétrico/empírico (`sortear_distancia`) | **`weibull_min`** (mejor por `BIC = 376.789,53`; `SSE = 1,7196`)                                | Analizada sobre `n = 131.232` registros (media `2,19 mi`, mediana `2,15 mi`, desvío `1,09 mi`, máx. `6,33 mi`). Validada con **QQ-plot** y opción de bootstrap empírico. |
| **Duración de Viaje (`duracion_min`)** | Conversión a km (`× 1,609`) y velocidad urbana aleatoria                                                 | Velocidad `N(21 km/h, 3 km/h)` → muestreo con **`nakagami`**                                    | Modela la variabilidad operativa del tránsito urbano a partir de la distancia empírica.                                                                                  |
| **Tarifa (`price`) y Residuos**        | Regresión Lineal `OLS` (`price ~ distance`) + ajuste directo de tarifa                                   | Residuos: **`lognorm`** (`SSE = 0,0914`, `AIC = 166.398,38`) / Tarifa simulada: **`johnsonsb`** | Se descompuso la componente determinística de distancia para analizar la dispersión residual del precio en categoría estándar.                                           |
| **Tiempo de Búsqueda**                 | Parametrización analítica por método de momentos (`sortear_busqueda`)                                    | **Gamma** y **Lognormal** (`media = 5,0 min`, `desvío = 1,5 min`)                               | Aserción estricta de valores positivos (`assert (x > 0).all()`) y comparación de percentiles (`p5`, `p95`).                                                              |

---

## Decisiones Técnicas Destacadas

- **Detección de sesgo en `timestamp`:** Durante el EDA se identificaron múltiples registros compartiendo exactamente el mismo `timestamp` (hasta 203 repeticiones en `viajes_Lyft`), evidenciando el ritmo del script de captura/scraping y no la llegada real de pasajeros. Por ese motivo, se descartó `timestamp.diff()` y se modeló el intervalo entre arribos mediante una distribución exponencial parametrizada por escenarios.
- **Restricción de dominio físico (soporte positivo):** Al ajustar la variable `distance`, las familias no acotadas como `dgamma` arrojaban menor error cuadrático global pero permitían valores negativos sin sentido físico. Se restringió la búsqueda en `Fitter` a familias de soporte estrictamente positivo (`lognorm`, `gamma`, `weibull_min`), priorizando coherencia de dominio y parsimonia (`BIC`).
- **Desacoplamiento Tarifa–Distancia:** En lugar de ajustar el precio de forma aislada desde el inicio, se aplicó una regresión `OLS` (`statsmodels`) para aislar el efecto lineal de la distancia y estudiar la distribución de sus residuos.
- **Reproducibilidad y modularidad:** Uso de generadores pseudoaleatorios controlados (`np.random.default_rng(42)`) y encapsulamiento de sorteos en funciones reutilizables (`sortear_IA`, `sortear_distancia`, `sortear_busqueda`) preparadas para integrarse en etapas posteriores de simulación.

---

## Stack Tecnológico

- **Lenguaje:** Python 3
- **Entorno:** Google Colab (Jupyter Notebook)
- **Manipulación y Análisis de Datos:** `pandas` (`2.2.3`), `numpy` (`< 2.3`)
- **Estadística y Ajuste de Distribuciones:** `scipy` (`scipy.stats`), `statsmodels` (`OLS`), `fitter` (`1.8.0`)
- **Visualización:** `matplotlib`

---

## Estructura del Repositorio

```text
Simulacion_EaE/
├── viajesLyft-Grupo 6 - TP4.ipynb   # Notebook completo: EDA, regresión OLS, ajuste de FDPs y simulación
└── README.md                        # Documentación y presentación del proyecto
```

---

## Cómo Ejecutar el Proyecto

### 1. Requisitos previos

- Cuenta de Google para ejecutar en **Google Colab** (recomendado, ya que el notebook monta Google Drive) o un entorno local con Jupyter y Python 3.
- Contar con el archivo fuente `dataset-uber_lyft.csv` (no incluido en el repositorio por su tamaño).

### 2. Instalación de dependencias

El notebook incluye la instalación automática de `fitter` y fija versiones compatibles de `numpy` y `pandas` para evitar conflictos de dependencias:

```bash
pip install fitter
pip install "numpy<2.3" "pandas==2.2.3" --force-reinstall
```

### 3. Ejecución

1. Abrí [`viajesLyft-Grupo 6 - TP4.ipynb`](viajesLyft-Grupo%206%20-%20TP4.ipynb) en Google Colab o Jupyter.
2. Si usás Colab, asegurate de tener `dataset-uber_lyft.csv` en tu Google Drive (o ajustá la variable `ruta` en la celda de carga de datos para apuntar a una ruta local).
3. Ejecutá las celdas de instalación, reiniciá la sesión si Colab lo solicita, y corré el notebook en orden secuencial.

---

## Contexto Académico y Autoría

- **Institución:** Universidad Tecnológica Nacional — Facultad Regional Buenos Aires (UTN FRBA)
- **Asignatura:** Simulación — Trabajo Práctico N.º 4 (Grupo 6)
- **Repositorio:** [SabrinaRabaglia/Simulacion_EaE](https://github.com/SabrinaRabaglia/Simulacion_EaE)
