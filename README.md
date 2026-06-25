# Optimización Paramétrica de Turborreactor con Postquemador

Este proyecto resuelve las ecuaciones termodinámicas del ciclo Brayton para el diseño conceptual de un motor de reacción. 

## 🛠️ Problema Resuelto
Al evaluar el rendimiento del motor variando la relación de presiones y temperaturas, un enfoque de fuerza bruta tradicional generaba cientos de millones de filas, superando el límite físico de Microsoft Excel y desbordando la memoria RAM local (8 GB).

## 🚀 Solución e Impacto
- **Procesamiento Eficiente**: Se programó un algoritmo en Python utilizando NumPy para procesar los cálculos directamente en memoria binaria.
- **Optimización Matemática**: Se sustituyó el análisis masivo de filas por métodos de optimización de la librería SciPy.
- **Interfaz Híbrida**: Se implementó la librería xlwings para mantener a Excel como panel de control visual para el usuario, ejecutando el motor físico en segundo plano.

## 🧰 Tecnologías Utilizadas
- Python 3
- NumPy & SciPy
- xlwings
- Microsoft Excel
