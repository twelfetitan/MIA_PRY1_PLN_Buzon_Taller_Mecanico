# Buzón inteligente de un taller mecánico

Proyecto de Modelos de Inteligencia Artificial (MIA).

Clasificación automática de mensajes de clientes en cinco categorías:
averias, mantenimiento, presupuestos, citas y recambios.

## Instalación

Python utilizado: 3.12.10.

Crear el entorno virtual:

    python -m venv .venv

Instalar las dependencias en Windows:

    .\.venv\Scripts\python.exe -m pip install -r requirements.txt

## Ejecución

Abrir notebook.ipynb en Visual Studio Code, seleccionar el kernel
del entorno .venv y ejecutar todas las celdas en orden.

La primera ejecución necesita conexión a Internet para descargar
el modelo preentrenado de Hugging Face.

## Función principal

clasificar(texto) devuelve un diccionario con la categoría,
la confianza y el enfoque utilizado.

Ejemplo:

    clasificar("Quiero reservar una cita para el lunes")

Resultado obtenido:

    {"categoria": "citas", "confianza": 0.939, "enfoque": "entrenado"}

Si la confianza es inferior al umbral de 0.5,
el sistema devuelve "no lo sé".

## Datos

- data/mensajes_taller.csv: 200 mensajes sintéticos.
- data/pares_genero.csv: 20 pares para evaluar el sesgo.
- docs/guia_etiquetado.md: criterios de etiquetado.

## Modelos y metodología

- TF-IDF y regresión logística.
- Transformer preentrenado Recognai/bert-base-spanish-wwm-cased-xnli.
- Validación cruzada de cinco particiones.
- Indicadores lingüísticos de intención.
- Seudonimización y aumento contrafactual.

## Resultados

| Modelo | Exactitud | F1 macro | Tiempo por mensaje |
|---|---:|---:|---:|
| Entrenado | 78.3 % | 0.779 | 1.51 ms |
| Zero-shot | 30.0 % | 0.235 | 155.30 ms |

## Código reutilizado

Funciones adaptadas del taller de MIA de Jose Ramón Cebolla
(MIA_PRY1_PLN_03_Taller.ipynb).

Se ha utilizado ChatGPT como asistencia en la generación de datos,
programación, revisión y documentación del proyecto.

Las limitaciones se detallan en docs/limitaciones.md.
