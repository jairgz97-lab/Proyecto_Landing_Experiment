# 🧪 Experimento A/B: Optimización de Conversión en Landing Page

Análisis estadístico de un experimento A/B realizado sobre dos versiones de una página de inicio (Landing A vs Landing B), con el objetivo de identificar qué variante genera mejor desempeño comercial y respaldar una decisión de negocio basada en datos.

## 📌 Objetivo

Evaluar si existen diferencias estadísticamente significativas entre la Landing A y la Landing B en términos de:
- Tasa de conversión de usuarios a clientes
- Gasto promedio por usuario convertido

Además, se explora si variables como la fuente de tráfico y el tipo de usuario están asociadas con la probabilidad de conversión, para generar recomendaciones accionables de negocio.

## 🗂️ Dataset

El conjunto de datos contiene **40,000 registros** sin valores nulos ni duplicados, con las siguientes columnas:

| Columna | Descripción |
|---|---|
| `user_id` | Identificador único del usuario |
| `date` | Fecha de exposición a la página |
| `landing` | Versión de la página mostrada (A o B) |
| `region` | Región geográfica del usuario |
| `dispositivo` | Tipo de dispositivo utilizado |
| `traffic_source` | Canal de adquisición (Organic, Ads, Email, Referral) |
| `user_type` | Tipo de usuario (nuevo o recurrente) |
| `converted` | Indica si el usuario convirtió (1) o no (0) |
| `gasto` | Monto gastado por el usuario (0 si no convirtió) |

## 🛠️ Herramientas y librerías

- **Python**: pandas, seaborn, matplotlib
- **Pruebas estadísticas**: scipy.stats (t-test, Levene, chi-cuadrado), statsmodels (Z-test de proporciones)

## 🔬 Metodología

Se aplicaron distintas pruebas de hipótesis según la naturaleza de cada variable:

| Análisis | Prueba estadística | Objetivo |
|---|---|---|
| Gasto promedio (A vs B) | Prueba T de Student (Welch) + Levene | Comparar medias de gasto entre variantes |
| Tasa de conversión (A vs B) | Z-test de proporciones | Comparar proporciones de conversión |
| Fuente de tráfico vs conversión | Chi-cuadrado de independencia | Evaluar asociación entre canal y conversión |
| Tipo de usuario vs conversión | Chi-cuadrado de independencia | Evaluar asociación entre historial de usuario y conversión |

En todos los casos se utilizó un nivel de significancia **α = 0.05**.

## 📊 Resultados principales

### Landing A vs Landing B

| Métrica | Landing A | Landing B | Resultado estadístico |
|---|---|---|---|
| Tasa de conversión | 12.57% (2,512 usuarios) | 15.96% (3,194 usuarios) | Z = -9.68, p = 3.76×10⁻²² |
| Gasto promedio (convertidos) | $61.09 | $68.75 | t = -9.48, p = 3.62×10⁻²¹ |

**Ambas diferencias son estadísticamente altamente significativas.** La Landing B supera a la Landing A tanto en volumen de conversión (+3.39 puntos porcentuales) como en valor económico generado por usuario convertido.

### Fuente de tráfico y conversión

Prueba de Chi-cuadrado: p = 0.034 (significativo). Aunque el canal **Organic** aporta el mayor volumen absoluto de conversiones (2,480), los canales de interacción directa muestran una tasa de conversión proporcional ligeramente superior:
- Email: 14.99%
- Ads: 14.74%
- Referral: 13.88%
- Organic: 13.79%

### Tipo de usuario y conversión

Prueba de Chi-cuadrado: p = 0.474 (no significativo). No existe evidencia de que el historial previo del usuario (nuevo vs. recurrente) esté asociado con su probabilidad de conversión. Las tasas son prácticamente equivalentes (Nuevos: 14.36%, Recurrentes: 14.09%).

## 💡 Recomendaciones de negocio

1. **Priorizar el despliegue de la Landing B**: presenta mejoras estadísticamente significativas tanto en tasa de conversión como en gasto promedio por usuario, consolidándose como la variante con mejor desempeño comercial.
2. **Optimizar la inversión en canales digitales directos**: se sugiere evaluar mayor asignación de presupuesto hacia Email Marketing y Ads, dado su rendimiento proporcional favorable frente a fuentes orgánicas y de referencia.
3. **No segmentar estrategias por tipo de usuario**: dado que no hay asociación significativa entre historial de visitas y conversión, no es necesario personalizar la landing según este criterio.

## 📁 Estructura del repositorio

```
├── Proyecto_Landing_Experiment.ipynb   # Notebook completo con análisis y código
├── README.md                            # Este archivo
```

## 🚀 Cómo ejecutar

```bash
pip install pandas seaborn matplotlib scipy statsmodels
jupyter notebook Proyecto_Landing_Experiment.ipynb
```

## ✍️ Autor

**Jair García Zamorano**
Biólogo y Analista de Datos
[LinkedIn](https://linkedin.com/in/jair-garcía-zamorano) · [GitHub](https://github.com/jairgyz97-lab)
