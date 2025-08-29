# Simulación de compuertas lógicas con Redes Neuronales en Wolfram Language

## Descripción
Este proyecto presenta un ejemplo sencillo de cómo entrenar redes neuronales artificiales en Wolfram Language con el fin de emular el comportamiento de tres compuertas lógicas básicas: **AND, OR y XOR**.

El programa emplea la función `NetTrain` para entrenar redes neuronales simples que reciben dos valores binarios (0 o 1) como entrada y producen como salida el resultado esperado de cada compuerta lógica.

---

## Estructura del Código

### Entradas
Se definen las combinaciones de entrada posibles para dos bits: (0,0), (0,1), (1,0) y (1,1).  

### Compuerta AND
La salida esperada es `0,0,0,1`.  
Se utiliza una red con una capa lineal seguida de una función de activación sigmoide.  
El resultado es que la red solo devuelve `1` cuando ambas entradas son iguales a `1`.  

### Compuerta OR
La salida esperada es `0,1,1,1`.  
La arquitectura utilizada es la misma que para AND.  
El resultado es que la red devuelve `1` cuando al menos una de las entradas es igual a `1`.  

### Compuerta XOR
La salida esperada es `0,1,1,0`.  
Se emplea una arquitectura más compleja, con una capa oculta de 2 neuronas, ya que XOR no es linealmente separable.  
El resultado es que la red predice `1` únicamente cuando las entradas son diferentes.  

---

## Resultados
- Para las compuertas **AND** y **OR**, las predicciones coinciden exactamente con los valores esperados.  
- Para la compuerta **XOR**, gracias a la capa oculta adicional, la red neuronal logra aproximar correctamente el comportamiento deseado.  

---

## Conclusión
Este ejemplo demuestra cómo, incluso utilizando redes neuronales muy simples, es posible reproducir el funcionamiento de compuertas lógicas fundamentales.  
Además, se evidencia que mientras **AND** y **OR** pueden resolverse con una sola capa, la compuerta **XOR requiere una red más compleja** para ser aprendida correctamente.  
