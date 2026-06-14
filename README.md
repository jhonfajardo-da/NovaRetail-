# 📊 NovaRetail+ | Análisis de Factores Asociados al Ingreso Anual

## 📖 Descripción del Proyecto

NovaRetail+ es una plataforma de comercio electrónico en Latinoamérica que busca comprender qué características y comportamientos de sus clientes están más relacionados con los ingresos generados para la empresa.

Este proyecto desarrolla un análisis exploratorio y correlacional utilizando técnicas estadísticas para identificar qué variables presentan una asociación significativa con el **ingreso anual generado por cada cliente**.

> ⚠️ Importante: Este análisis es correlacional. Las relaciones encontradas no implican causalidad.

---

## 🎯 Objetivo de Negocio

Responder la siguiente pregunta:

**¿Qué factores del comportamiento del cliente están más fuertemente asociados con el ingreso anual generado?**

Los resultados permitirán al equipo de Crecimiento y Retención enfocar sus estrategias en los factores con mayor impacto potencial sobre los ingresos.

---

## 📂 Dataset

El conjunto de datos contiene:

* **15.000 registros**
* **12 variables**
* Sin valores nulos

### Variables analizadas

| Variable                  | Descripción                                 |
| ------------------------- | ------------------------------------------- |
| edad                      | Edad del cliente                            |
| nivel_ingreso             | Ingreso anual estimado del cliente          |
| visitas_mes               | Número de visitas mensuales                 |
| compras_mes               | Número de compras mensuales                 |
| gasto_publicidad_dirigida | Inversión publicitaria asignada             |
| satisfaccion              | Nivel de satisfacción (1-5)                 |
| miembro_premium           | Cliente Premium (1) o No Premium (0)        |
| abandono                  | Cliente abandonó la plataforma (1) o no (0) |
| tipo_dispositivo          | Móvil, escritorio o tablet                  |
| region                    | Región geográfica del cliente               |
| ingreso_anual             | Ingreso anual generado para la empresa      |

---

## 🛠️ Herramientas Utilizadas

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* SciPy
* Jupyter Notebook

---

## 🔍 Metodología

### 1. Exploración y limpieza de datos

* Validación de estructura del dataset.
* Revisión de tipos de datos.
* Verificación de valores faltantes.
* Estadística descriptiva.

### 2. Análisis Exploratorio de Datos (EDA)

* Distribuciones de variables numéricas.
* Identificación de patrones y dispersión.
* Visualización de correlaciones.

### 3. Análisis Estadístico

Se utilizaron distintos métodos según el tipo de variable:

#### Correlación de Pearson

Evaluar relaciones lineales entre variables numéricas.

#### Correlación de Spearman

Evaluar relaciones monotónicas y validar robustez de los resultados.

#### Correlación Punto-Biserial

Analizar relaciones entre variables binarias y una variable numérica.

#### V de Cramér

Medir asociaciones entre variables categóricas.

---

## 📈 Principales Hallazgos

### 1. La frecuencia de compra es el principal impulsor de ingresos

La variable **compras_mes** mostró la asociación más fuerte con el ingreso anual generado.

**Implicación:**
Las estrategias enfocadas en aumentar la frecuencia de compra podrían generar un mayor impacto en los ingresos que aquellas centradas únicamente en aumentar el tráfico.

---

### 2. Las visitas tienen una asociación positiva, pero moderada

Los usuarios que visitan más la plataforma tienden a generar mayores ingresos, aunque la relación es considerablemente menor que la observada para las compras.

**Implicación:**
No basta con atraer usuarios; es necesario optimizar la conversión de visitas en compras.

---

### 3. La membresía Premium presenta una relación débil con el ingreso anual

La condición de miembro Premium muestra una asociación positiva pero limitada con los ingresos.

**Implicación:**
Existe una oportunidad para fortalecer la propuesta de valor del programa Premium y aumentar su impacto económico.

---

### 4. El abandono no muestra una asociación significativa con el ingreso anual

No se encontró evidencia estadística de que los clientes que abandonan generen ingresos significativamente distintos a quienes permanecen.

**Implicación:**
El abandono podría estar influenciado por variables distintas a las analizadas en este estudio.

---

### 5. La región geográfica no influye en el abandono

La asociación entre región y abandono fue prácticamente nula.

**Implicación:**
No se justifican estrategias de retención diferenciadas únicamente por ubicación geográfica.

---

### 6. El tipo de dispositivo no determina la adopción Premium

No se encontró una relación relevante entre el dispositivo utilizado y la membresía Premium.

**Implicación:**
Las campañas de conversión deberían enfocarse en comportamiento y segmentación de usuarios más que en el canal de acceso.

---

## 📊 Conclusiones

Los resultados indican que el comportamiento transaccional del cliente, especialmente la frecuencia de compra, es el factor más estrechamente relacionado con los ingresos generados.

Por el contrario, variables como la región geográfica, el dispositivo utilizado o la condición de abandono muestran asociaciones débiles o inexistentes dentro de este conjunto de datos.

Estos hallazgos pueden servir como punto de partida para diseñar estrategias de crecimiento basadas en evidencia y orientar futuros modelos predictivos.

---

## 🚀 Próximos Pasos

* Construir modelos predictivos de abandono (Churn Prediction).
* Implementar segmentación de clientes mediante clustering.
* Analizar cohortes de usuarios.
* Evaluar el impacto de campañas publicitarias sobre la frecuencia de compra.
* Desarrollar dashboards interactivos para seguimiento de métricas clave.

---

## 👨‍💻 Autor

**Jhon Fajardo**

Analista de Datos Junior

📧 [rofajhon@gmail.com](mailto:rofajhon@gmail.com)

🔗 LinkedIn: *([Agregar enlace a tu perfil](https://www.linkedin.com/in/jhon-fajardo-ingeniero-de-sistemas-data-analyst/))*
