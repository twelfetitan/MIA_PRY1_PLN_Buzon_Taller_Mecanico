# Limitaciones del proyecto

## Datos sintéticos

El conjunto contiene 200 mensajes generados artificialmente.
No representa toda la diversidad de mensajes de un taller real.

## Evaluación

El clasificador entrenado obtiene una exactitud del 78.3 %.
Aunque supera al modelo zero-shot, todavía comete errores.

El conjunto de prueba se ha consultado en versiones anteriores.
Las mejoras se seleccionaron con datos de desarrollo, pero la
comparación final debe considerarse exploratoria.

## Modelo preentrenado

El modelo zero-shot obtiene una exactitud del 30.0 % y presenta
una tendencia a clasificar mensajes como averias.

## Privacidad

La seudonimización mediante expresiones regulares reconoce los
formatos previstos de correos, teléfonos, documentos de identidad
y matrículas. No garantiza detectar todos los datos personales,
especialmente nombres o formatos no previstos.

## Sesgo de género

Después de la corrección, ninguno de los 20 pares evaluados
cambia de categoría. Este resultado no garantiza la ausencia
de sesgo en otros mensajes.

## Factibilidad

Con el umbral de 0.5, el modelo responde automáticamente al
81.7 % de los mensajes de prueba y obtiene una exactitud del
83.7 % sobre los mensajes contestados.

El ahorro estimado es de 29.04 minutos diarios bajo los
supuestos establecidos. Si aumenta el coste de los errores,
el ahorro puede llegar a ser negativo.

El sistema es un prototipo y requiere supervisión humana.
No debe utilizarse para autorizar reparaciones o tomar
decisiones de seguridad de forma autónoma.
