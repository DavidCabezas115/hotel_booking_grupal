# Análisis de reservas y cancelaciones hoteleras (Hotel Booking Demand)

Trabajo grupal de la asignatura **Fundamentos de Análisis y Preprocesamiento de Datos** (Grupo 5).
Análisis exploratorio, relación entre variables y contraste de hipótesis sobre más de 119.000 reservas de dos hoteles de Portugal, con foco en entender **qué factores se asocian con la cancelación de reservas**.

## Dataset

- **Nombre:** Hotel Booking Demand (`hotel_bookings.csv`)
- **Contenido:** reservas reales de un hotel vacacional (*Resort Hotel*, Algarve) y un hotel urbano (*City Hotel*, Lisboa). Los datos están anonimizados.
- **Tamaño original:** 32 variables (binarias, numéricas continuas y discretas, categóricas y una fecha).
- **Tras la limpieza:** 119.188 reservas, guardadas en `hotel_bookings_clean.parquet`.
- **Fuente:** Antonio, de Almeida y Nunes (2019), *Data in Brief*; disponible en [Kaggle](https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand).

## Preguntas de negocio

| ID | Pregunta |
|----|----------|
| P1 | ¿Cuál es la tasa de cancelación global y cómo difiere entre City Hotel y Resort Hotel? |
| P2 | ¿Qué características de la reserva (antelación, depósito) se asocian con una mayor cancelación? |
| P3 | ¿Qué perfil de huésped (tipo de cliente) cancela menos? |

## Principales resultados

- La tasa de cancelación global es de **37,1 %**: **41,8 %** en City Hotel frente a **27,7 %** en Resort Hotel (χ² de independencia, p < 0,001; V de Cramér = 0,14).
- A mayor antelación, mayor riesgo de cancelar: las reservas canceladas se hicieron con 144,8 días de media, frente a 80,1 días de las no canceladas (t de Welch, p < 0,001; d de Cohen = 0,61).
- Las reservas con depósito *Non Refund* presentan una tasa de cancelación de 99,4 %, frente a 28,4 % con *No Deposit*. Son asociaciones observadas, no demuestran causalidad.
- El tipo de cliente con menor cancelación es *Group* (8,2 %), aunque con pocas reservas. *Transient* tiene la tasa más alta (40,8 %).
- La tarifa media (ADR) de los clientes *Transient* (108,7 €) es significativamente mayor que la del resto (ANOVA de Welch, p < 0,001; efecto pequeño, η² = 0,04).

## Estructura del repositorio

```
trabajo_grupal_eda/
├── booking_dataset_clean_data.ipynb    # Limpieza y calidad de los datos
├── 03_comportamiento_individual.ipynb  # Análisis exploratorio por variable
├── Analisis_bivariante.ipynb           # Relación entre variables
├── testes_hipotesis_.ipynb             # Contraste de hipótesis
├── hotel_bookings.csv                  # Dataset original
├── hotel_bookings_clean.parquet        # Dataset limpio
├── documentos/                         # Informe técnico y material de apoyo
├── requirements.txt                    # Dependencias de Python
└── README.md
```

## Metodología

1. **Preparación y limpieza:** tratamiento de valores nulos, duplicados e incoherencias, outliers (IQR y winsorización) e ingeniería de variables (por ejemplo `total_nights`, `total_guests`, `has_company`).
2. **Comportamiento individual:** estadísticos descriptivos, asimetría y curtosis, histogramas, gráficos de densidad y diagramas de caja.
3. **Relación entre variables:** cruces numérica-numérica, categórica-categórica y numérica-categórica.
4. **Contraste de hipótesis** (α = 0,05):
   - Chi-cuadrado de independencia: `is_canceled` y `hotel`.
   - t de Student para dos muestras (Welch): `lead_time` según `is_canceled`.
   - ANOVA de un factor (Welch): `adr` según `customer_type`.
5. **Conclusiones y recomendaciones de negocio.**

## Cómo ejecutarlo

Requiere Python 3 y Jupyter.

```bash
# 1. Clonar el repositorio
git clone https://github.com/DavidCabezas115/hotel_booking_grupal.git
cd trabajo_grupal_eda

# 2. Crear y activar un entorno virtual
python -m venv .venv
.venv\Scripts\activate          # Windows
# source .venv/bin/activate     # macOS / Linux

# 3. Instalar dependencias
pip install -r requirements.txt

# 4. Abrir los notebooks
jupyter notebook
```

Orden recomendado de ejecución: `booking_dataset_clean_data.ipynb` (genera `hotel_bookings_clean.parquet`) y después el resto de los notebooks.

## Tecnologías

Python, Pandas, NumPy, Matplotlib, Seaborn, SciPy y statsmodels.

## Autores

| Integrante | Responsabilidad |
|------------|-----------------|
| David Cabezas | Limpieza y calidad de los datos |
| Carlos Ojinaga | Comportamiento individual |
| Gabriel Hernández | Relación entre variables |
| Barbara Mariani de Paula | Prueba de hipótesis |

## Referencias

- Antonio, N., de Almeida, A. y Nunes, L. (2019). Hotel booking demand datasets. *Data in Brief*, 22, 41-49.
- Mostipak, J. (2020). *Hotel booking demand* [Conjunto de datos]. Kaggle. https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand