# Análisis Estratégico de Ventas y Clientes (E-commerce Brasileño - Olist)

## Visión General

Este proyecto consiste en un análisis de datos integral para una plataforma de e-commerce brasileña (Olist). Se aborda desde la **Ingeniería de Datos** hasta la **Segmentación de Clientes (RFM)** y el **Análisis Descriptivo**, con el objetivo de proporcionar un **plan de acción claro y basado en datos** para las áreas de Marketing, Logística e Inventario.

El proyecto demuestra dominio en la manipulación de datos con **Python/Pandas** y la creación de *insights* estratégicos.

---

## Habilidades y Tech Stack

* **Lenguajes:** Python (Pandas, SQL).
* **Librerías Clave:** Pandas, NumPy, Plotly Express (Visualización Interactiva).
* **Técnicas:** Ingeniería de Características (Feature Engineering), Análisis de Series de Tiempo, Segmentación RFM (Recency, Frequency, Monetary), `pd.qcut` con manejo de excepciones (`duplicates='drop'`).
* **SQL:** Uso de `sqlite3` para consultas complejas, `JOIN` y funciones de agregación.

---

##  Estructura del Proyecto y Data Engineering

El proyecto comenzó con la consolidación de **seis datasets** separados (pedidos, clientes, productos, pagos, etc.) en un único **DataFrame Maestro**.

| Habilidad Demostrada | Descripción Técnica |
| :--- | :--- |
| **Consolidación de Datos** | Uso de múltiples `pd.merge()` para unir tablas con diferentes claves (`order_id`, `customer_id`, etc.). |
| **Limpieza y Formato** | Conversión explícita de *timestamps* (`order_purchase_timestamp`) a formato `datetime` para el análisis temporal. |
| **Traducción** | Integración de la tabla de traducción para obtener nombres de categorías legibles en inglés (`product_category_name_english`). |

---

##  Hallazgos Clave del Análisis Descriptivo (SQL y Tendencias)

El análisis exploratorio reveló las tendencias críticas para el crecimiento del negocio:

### 1. Tendencias de Venta (Análisis Temporal)
* Se identificó una **tendencia de crecimiento mensual** constante desde 2017.
* Se detectaron **picos estacionales** críticos (ej., Noviembre/Diciembre) cruciales para la planificación de inventario. La visualización se realizó con **Plotly Express** para ofrecer **interactividad** y claridad.

### 2. Geografía y Demanda
* La base de clientes está altamente **concentrada** en la región Sureste de Brasil. El estado de **São Paulo (SP)** domina, agrupando la mayor parte de la demanda.
* **Implicación Logística:** Los esfuerzos de distribución y las bodegas deben priorizar esta región para optimizar costos y tiempos de entrega.

### 3. Rendimiento de Pagos
* El método de **'credit_card'** registra el **ticket promedio más alto**, confirmando que los clientes con mayor poder adquisitivo tienden a preferir la tarjeta. Esto valida incentivar promociones con este método de pago.

---

##  Segmentación RFM: De Datos a Estrategia de Marketing

Se implementó el análisis RFM para clasificar a los clientes y asignarles una estrategia de negocio clara.

### 💪 Habilidades Técnicas Demostradas
* **Manejo de Distribución:** Se resolvió el problema de **baja frecuencia de compra** (muchos clientes compran solo una vez) utilizando **`duplicates='drop'`** en `pd.qcut` y el método **`.factorize()`** para generar los scores de Frecuencia (F) de forma robusta.
* **Lógica Adaptada:** Se creó una **lógica de segmentación adaptada** que clasifica a los clientes en 7 segmentos, resolviendo el problema de la excesiva cantidad de clientes en la categoría "Otros".

###  Conclusiones Estratégicas del Mapeo
| Segmento RFM | Clasificación | Plan de Acción Estratégica |
| :--- | :--- | :--- |
| **Champions** | Máximo Valor, Recientes. | **Retención VIP:** Recompensar su lealtad con acceso exclusivo a ofertas. |
| **Promising High Spender** | Gasto Alto, Comprador Único Reciente. | **Conversión:** Campañas intensivas para asegurar la **segunda compra** y convertirlos en Loyal Buyers. |
| **At Risk High Value** | Gasto Máximo, Antiguo. | **Reactivación Urgente:** Campañas personalizadas con incentivos fuertes para prevenir la fuga de clientes valiosos. |
| **Loyal Buyers** | Frecuencia Alta, Activos. | **Crecimiento:** Incentivar el volumen y el valor de compra mediante *upselling* y programas de lealtad. |
| **Hibernating** | Bajo Valor, Inactivos. | **Bajo Costo:** Inversión mínima en reactivación. |

---

##  Valor del Proyecto

En este proyecto se desmuestran habilidades para:
1.  **Manejar datos no estructurados** y consolidarlos en una única fuente de verdad.
2.  **Traducir preguntas de negocio** en *queries* SQL y análisis estadísticos robustos.
3.  **Crear un modelo de segmentación accionable** (RFM) que permite a las áreas de Marketing asignar el presupuesto con precisión, maximizando el **Customer Lifetime Value (CLV)**.