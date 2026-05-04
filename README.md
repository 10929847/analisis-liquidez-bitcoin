# Análisis Cuantitativo de Liquidez y Anomalías en Bitcoin

Este proyecto es un análisis diagnóstico completo diseñado para responder a una pregunta fundamental en el trading algorítmico e institucional: **¿Qué causa los shocks repentinos en el precio de Bitcoin y en qué momentos es estadísticamente más seguro operar?**

## 🎯 Problema de Negocio y Objetivo
En estrategias de trading algorítmico, los "shocks" o anomalías de precio provocan deslizamientos severos (*slippage*) y pérdida de capital. El objetivo de este proyecto es:
1. Detectar estadísticamente las anomalías en la estructura del precio.
2. Identificar si dichos shocks son causados por capital institucional (ballenas) o por simples vacíos de liquidez.
3. Proporcionar recomendaciones accionables basadas en franjas horarias de mercado para optimizar estrategias de trading.

## 📁 Dataset
- **Fuente:** Dataset de precios horarios de Bitcoin obtenido de fuentes públicas de datos financieros.
- **Columnas originales:** `Open`, `High`, `Low`, `Close`, `Volume`, `Hora`.
- **Columnas calculadas:** `log_return`, `z_score`, `volatility` (rango intraperiodo), `abs_return` (retorno absoluto), `amihud`, `is_anomaly`, `movement_type`.
- **Limpieza aplicada:** Forward fill para OHLC, imputación de volumen por media móvil horaria, eliminación de ceros.

## 🛠️ Stack Tecnológico y Métricas
*   **Lenguaje:** Python (`pandas`, `numpy`, `seaborn`, `matplotlib`).
*   **Técnicas Cuantitativas:**
    *   **Media Móvil Exponencial (EMA 200):** Para clasificar tendencia macro (Alcista vs Bajista).
    *   **Z-Score sobre Retornos Logarítmicos:** Para estacionariedad de la serie temporal y detección de anomalías ($|Z| > 2$).
    *   **Correlación Agregada por Hora:** Demuestra que las horas con mayor liquidez promedio concentran más anomalías.
    *   **Volatilidad Real Intraperiodo:** `(High - Low) / Close` para medir la oscilación real del precio dentro de cada vela horaria.
    *   **Ratio de Iliquidez de Amihud (2002):** `|Retorno| / Volumen` para clasificar cada anomalía individual como *Movimiento Institucional* (bajo Amihud) o *Vacío de Liquidez* (alto Amihud).

## 📊 Resultados Clave
| Métrica | Valor |
|---|---|
| Correlación de Pearson (Liquidez vs Anomalías por Hora) | **0.88** |
| Franja de máximo riesgo | **13:00 - 16:00 UTC** (Solape Londres/NY) |
| Tipo de anomalía dominante en horas de alta liquidez | Movimiento Institucional (Absorción) |
| Tipo de anomalía dominante en horas de baja liquidez | Vacío de Liquidez (Slippage) |

## 💡 Recomendaciones de Negocio

**Riesgo Máximo (Solape de Mercados):** El solape entre las sesiones de Londres y Nueva York (13:00 - 16:00 UTC) concentra la mayor correlación entre liquidez e inyección de anomalías. Las ballenas usan estos picos de liquidez para absorber grandes órdenes de mercado. Estrategias pasivas deben desactivarse o ampliar spreads en esta franja.

**Riesgo por Iliquidez (Sesión Asiática):** Durante la sesión Asiática profunda, se detectan anomalías catalogadas como "Vacíos de Liquidez" por su altísimo Ratio de Amihud. Si bien ocurren menos anomalías, el coste de impacto (*price impact*) es mucho mayor por cada dólar comerciado.

## 🚀 Cómo usar este proyecto
1. Instalar dependencias: `pip install -r requirements.txt`
2. Abrir y ejecutar las celdas secuencialmente en `analisis.ipynb`.
3. Revisar las gráficas y conclusiones al final del notebook.

## 📦 Dependencias
Ver `requirements.txt`.

---
*Este análisis fue diseñado para maximizar el entendimiento estructural del criptomercado y minimizar el riesgo asociado a la ejecución en horas inadecuadas.*
