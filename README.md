# Buzón inteligente de un taller mecánico

Proyecto individual de MIA · PLN.

Clasificación de mensajes de clientes en cinco categorías: `averias`, `mantenimiento`, `presupuestos`, `citas` y `recambios`.

## Instalación (Windows / VS Code)

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

En VS Code, abre `notebook.ipynb` y selecciona el intérprete de `.venv` como kernel. Ejecuta todas las celdas en orden y guarda las salidas.

## Estado inicial

El notebook reproduce todavía el ejemplo de secretaría del instituto. El archivo `ejemplo_secretaria.csv` se conserva en la raíz para poder ejecutar el taller original. Más adelante se sustituirá por los datos propios en `data/`.

La guía de etiquetado se redactará en `docs/guia_etiquetado.md` antes de crear los datos.

Tras comprobar el entorno se fijarán las versiones instaladas en `requirements.txt`:

```powershell
.\.venv\Scripts\python.exe -m pip freeze > requirements.txt
```

## Código y datos de partida

`notebook.ipynb` y `ejemplo_secretaria.csv`: materiales del taller MIA_PRY1_PLN_03_Taller del profesor Jose Ramón Cebolla, IES Dr. Lluís Simarro.
