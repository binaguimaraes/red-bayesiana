# red-bayesiana
Este proyecto implementa un modelo probabilístico sencillo para estimar la probabilidad de que un cliente realice una compra según su historial, el tiempo en el sitio y si hizo clic en una promoción.

## Sistema de Predicción de Compra

Este proyecto calcula la probabilidad de que un cliente realice una compra basándose en tres factores:

- Historial de compras
- Tiempo en el sitio
- Clic en promoción

El modelo utiliza una tabla de probabilidades predefinida y devuelve:

- Probabilidad de comprar
- Probabilidad de no comprar

## Cómo funciona

1. El usuario proporciona las evidencias (0 o 1):
   - 1 = sí
   - 0 = no

2. La función `calcular_probabilidad_compra()` recibe estas evidencias.

3. El programa consulta la tabla de probabilidades y devuelve el resultado.
