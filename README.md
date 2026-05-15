# 🚀 Predicción de Criptoactivos con Inteligencia Artificial y Dashboard Web

Este proyecto utiliza **Python** y algoritmos de **Machine Learning** para analizar el mercado de criptomonedas en tiempo real y generar predicciones de precios a 15 días. Los resultados se procesan automáticamente y se visualizan en un dashboard profesional de WordPress.

## Características del Proyecto
- Análisis de Datos: Extracción de datos históricos de Bitcoin, Ethereum, Solana y Binance Coin.
- Modelo Predictivo: Implementación de un modelo de Regresión Lineal utilizando la librería Scikit-Learn.
- Automatización: Los resultados se exportan a una base de datos en Google Sheets mediante API.
- Visualización: Integración de gráficas dinámicas de TradingView y resultados propios en una web de WordPress.

##  Tecnologías Utilizadas
- Lenguaje: Python 
- Librerías: Pandas, Scikit-Learn, Gspread (Google Sheets API).
- Web: WordPress con integración de IFrames y HTML personalizado.
- Datos de Mercado: TradingView Widgets.

## Resultados del Modelo
El modelo calcula el **Error Absoluto Medio (MAE)** para medir la precisión de las predicciones:
| Activo | Precisión (1 día) | Estado |

## Cómo ejecutar el código
1. Clona este repositorio: `git clone https://github.com/carlo032/Proyecto-de-Ingenieria--Entrega-Final/issues`
2. Instala las dependencias: `pip install -r requirements.txt`
3. Configura tus credenciales de Google Sheets en el archivo `json` correspondiente.
4. Ejecuta el script principal: `Activos_(Proyecto_Ingeniería).ipynb` 
`Predicciones_Activos_(Proyecto_Ingeniería).ipynb `

##  Ver Proyecto en Vivo
Puedes ver el resultado final y el análisis financiero en mi web:
[🔗 Mi Dashboard de Inversión]( https://dev-entrega-final-proyecto.pantheonsite.io)

---
*Nota: Este proyecto tiene fines educativos. Las predicciones financieras no deben tomarse como consejos de inversión.*
