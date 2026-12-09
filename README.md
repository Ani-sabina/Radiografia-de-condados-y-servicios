# Radiografía del Medio Oeste: pobreza y densidad por condado

Análisis exploratorio de un conjunto de datos demográficos de **437 condados**
de cinco estados del Medio Oeste de EE. UU. (Illinois, Indiana, Ohio, Míchigan
y Wisconsin). El proyecto usa Python, pandas, NumPy y Matplotlib para describir
cómo se reparten la pobreza, la población y la densidad entre los condados.

## Pregunta de partida

> ¿Cómo se distribuyen la pobreza y la densidad de población entre los
> condados del Medio Oeste, y qué tan desiguales son unos condados respecto
> a otros?

El enfoque es **descriptivo**: sirve para ver patrones dentro de esta muestra,
no para explicar sus causas ni para extrapolar a otras regiones.

## Resumen del conjunto de datos

| Característica | Valor |
| --- | --- |
| Unidad de observación | Un condado (identificado por `PID`) |
| Filas × columnas | 437 × 28 |
| Estados | 5 (IL 102, IN 92, OH 88, MI 83, WI 72 condados) |
| Valores nulos | 0 |
| Filas duplicadas | 0 |
| Condados en área metropolitana (`inmetro = 1`) | 150 (≈ 34 %) |
| Categorías en `category` | 16 (la más frecuente, `AAR`, con 193 condados) |

Los nombres de condado se repiten entre estados (hay 320 nombres distintos
para 437 filas), así que `county` no sirve como identificador por sí solo.

## Estructura del repositorio

```
.
├── README.md
├── notebook_eda.ipynb     # análisis exploratorio e interpretaciones
├── datos/
│   └── datos.csv          # conjunto de datos (437 filas, 28 columnas)
└── graficos_univariantes.png
```

> Ajusta los nombres de archivo si tu notebook o tus carpetas se llaman de
> otra forma.

## Cómo reproducirlo

```bash
pip install pandas numpy matplotlib
jupyter notebook notebook_eda.ipynb
```

Ejecuta las celdas en orden y mantén la ruta relativa `datos/datos.csv`, que es
la que lee el notebook.

## Diccionario de variables

### Identificación y territorio

| Variable | Descripción |
| --- | --- |
| `PID` | Identificador numérico del condado. |
| `county` | Nombre del condado. |
| `state` | Estado (IL, IN, OH, MI, WI). |
| `area` | Superficie del condado. |
| `inmetro` | 1 si el condado está en un área metropolitana, 0 si no. |
| `category` | Código de clasificación del condado (16 valores distintos). |

### Población

| Variable | Descripción |
| --- | --- |
| `poptotal` | Población total. |
| `popdensity` | Densidad de población (habitantes por unidad de área). |
| `popadults` | Población adulta. |
| `popwhite`, `popblack`, `popamerindian`, `popasian`, `popother` | Población por grupo racial, en número de personas. |
| `percwhite`, `percblack`, `percamerindan`, `percasian`, `percother` | Los mismos grupos, como porcentaje de la población total. |

