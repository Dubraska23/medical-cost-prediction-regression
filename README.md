# 🏥 Health Insurance Cost Prediction: Linear Regression Analysis
### Análisis Predictivo de Primas Médicas y Factores de Riesgo

Este proyecto desarrolla un modelo de regresión para estimar los gastos médicos anuales de asegurados basándose en atributos demográficos y hábitos de salud. El objetivo es proporcionar una herramienta técnica para el cálculo de primas basada en evidencia, identificando al tabaquismo y el IMC (Índice de Masa Corporal) como los principales drivers de costo.

---

## 🛡️ Visión de Gobierno de Datos y Privacidad
El manejo de datos de salud e información personal requiere un marco de **Data Governance** estricto para asegurar el cumplimiento normativo (GDPR/HIPAA):

1. **Privacidad y Ética del Dato:** Aunque el dataset es sintético/anonimizado, el proyecto sigue protocolos de gobernanza para el manejo de variables sensibles (salud, edad, región), asegurando que el modelo no genere sesgos discriminatorios injustificados.
2. **Estandarización de Transformaciones:** Se implementa una **Transformación Logarítmica** en la variable objetivo (`charges`). Desde el gobierno del dato, esto se documenta como un estándar de calidad para manejar distribuciones asimétricas (skewness), garantizando la estabilidad estadística del activo de información.
3. **Calidad en el Feature Engineering:** Uso de técnicas de *One-Hot Encoding* gobernadas para variables categóricas (sexo, región, fumador), permitiendo la interpretabilidad técnica del linaje de datos en modelos lineales.
4. **Validación de Integridad:** Control de calidad sobre variables críticas como el BMI (IMC), asegurando que los valores extremos no distorsionen la predicción de riesgo para el negocio asegurador.

---

## 🎯 Capacidades Técnicas
- **Regresión Lineal Múltiple:** Modelado de la relación entre factores de estilo de vida y costos financieros.
- **Normalización de Datos:** Aplicación de `np.log()` para estabilizar la varianza de los montos económicos.
- **Análisis de Coeficientes:** Cuantificación del impacto de ser fumador frente a no fumador en la valoración del riesgo.
- **Predicción Inversa:** Uso de la función exponencial para retornar los resultados del logaritmo a dólares americanos reales, facilitando la interpretación para stakeholders de negocio.

---

## 📊 Fuente de los Datos
- **Dataset:** `insurance.csv` (referenciado frecuentemente como "Medical Cost Personal Datasets").
- **Variables:** Edad, Sexo, IMC (BMI), Hijos, Fumador, Región y Gastos (Charges).

---

## 🛠️ Stack Tecnológico
- **Lenguaje:** Python 3.10+
- **Machine Learning:** `Scikit-learn` (LinearRegression).
- **Análisis de Datos:** `Pandas`, `Numpy`.
- **Visualización:** `Matplotlib`, `Seaborn`.

---

## 🚀 Cómo utilizar este proyecto
1. Clona el repositorio.
2. Asegúrate de tener el archivo de datos `insurance.csv` en la raíz.
3. Instala las dependencias:
   ```bash
   pip install pandas numpy scikit-learn matplotlib seaborn
