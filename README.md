# Minitarea 2: la Luna como planeta

Minitarea 2 de Mecánica Celeste (2026-2), Universidad de Antioquia, profesor Jorge I. Zuluaga. Autor: Mateo Chavarria Gonzalez.

La Luna orbita alrededor de la Tierra, pero ¿qué la atrae más, la Tierra o el Sol? Este notebook compara la aceleración que el Sol le hace a la Luna con la que le hace la Tierra durante todo 2026, y revisa si en algún momento la del Sol es menor.

## Qué hace

1. Consulta a SPICE (con pymcel) las posiciones del Sol, la Tierra y la Luna respecto al baricentro del Sistema Solar, una por día durante 2026.
2. Calcula las aceleraciones sobre la Luna con la formulación del problema de N cuerpos vista en clase.
3. Resume sus magnitudes en una tabla (promedio, desviación estándar, mínimo, mediana, máximo, rango e IQR) y calcula la razón entre las dos.
4. Grafica las dos aceleraciones y su razón con plotly.

## Resultado

La razón entre la aceleración del Sol y la de la Tierra sobre la Luna va de 1.85 a 2.55, con un promedio de 2.20. Nunca baja de 1: la aceleración del Sol es siempre mayor, así que la Luna se mueve alrededor del Sol, perturbada por la Tierra.

## Contenido

| Archivo | Qué es |
|---|---|
| `La_Luna_como_planeta.ipynb` | Notebook de la minitarea. |
| `LICENSE` | Licencia MIT. |

## Cómo correrlo

Se escribió y corrió en Google Colab. Abre el notebook y ejecuta las celdas en orden; la primera instala `pymcel`. Las demás librerías (NumPy, pandas y plotly) ya vienen en Colab.

## Fuentes

- **pymcel**, la librería del curso, para las constantes (μ del Sol, la Tierra y la Luna) y la consulta a SPICE.
- **SPICE** (NASA/NAIF), kernels que carga pymcel, para las posiciones.
- Notación y formulación del problema de N cuerpos de la Clase 4 del curso (prof. Zuluaga).

## Uso de IA

Se usó Claude (Anthropic) como asistente para la gráfica y para revisar y redactar las celdas de texto. El código fue revisado y el profesor lo evaluó como parte del curso.

## Licencia

MIT, © 2026 Mateo Chavarria Gonzalez. Ver [`LICENSE`](LICENSE).
