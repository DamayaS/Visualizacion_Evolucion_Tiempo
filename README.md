# Rediseño de una visualización: evolución de la percepción económica (2014–2019)

Análisis crítico de un gráfico mal diseñado, reestructuración de sus datos en formato *tidy* y propuesta de una nueva visualización, creada con **Scimago Graphica**, que corrige los errores detectados y comunica el mensaje principal de un vistazo.

> Proyecto de la asignatura *Visualización interactiva de la información* del Máster en Análisis y Visualización de Datos Masivos (2026).

![Propuesta de visualización](grafico_propuesta.png)

---

## Objetivos

- Identificar y describir los errores de diseño de la visualización original.
- Estructurar los datos para que se puedan visualizar correctamente.
- Diseñar una nueva visualización que permita una interpretación intuitiva y eficiente.

## Herramientas

| Fase | Herramienta | Uso |
| --- | --- | --- |
| Limpieza y normalización | **OpenRefine** | Normalización de las categorías de respuesta y revisión de la consistencia de los valores |
| Estructuración de datos | **Excel** | Construcción del dataset en formato *tidy* y validación de los porcentajes |
| Visualización | **SCImago Graphica** | Diseño del gráfico de líneas final: color, etiquetas, ejes, título y subtítulo |

## 1. Errores de diseño identificados

| # | Error | Problema que causa |
| --- | --- | --- |
| 1 | Tridimensionalidad injustificada | Distorsiona la percepción y dificulta estimar los valores |
| 2 | Barras agrupadas | Impide comparar proporciones dentro de un mismo periodo |
| 3 | Color sin significado | Los colores no refuerzan el sentido positivo o negativo de las respuestas |
| 4 | Orden no gradual de las categorías | La lectura empieza por *So-so* y deja *Good*, la categoría clave, al final |
| 5 | Título sin contexto | No indica fuente, muestra ni ámbito de la encuesta |
| 6 | Intervalos temporales irregulares | 4 años entre la 1.ª y la 2.ª oleada, frente a 1 año entre la 2.ª y la 3.ª |
| 7 | Error tipográfico en el título | `..` en lugar de `…` resta credibilidad |
| 8 | Etiquetas temporales inconsistentes | Formatos distintos y un detalle innecesario de mes y año |
| 9 | Nomenclatura no estándar | *So-so* y *No-response* en lugar de términos consolidados |
| 10 | Exceso de etiquetas | Ruido visual que aumenta la carga cognitiva |

## 2. Limpieza y estructuración de los datos

Los datos del gráfico original se transcribieron y se normalizaron con **OpenRefine** y **Excel** hasta obtener un dataset en formato *tidy*: cada fila es una observación, cada columna una variable y cada celda contiene un único valor. Esta estructura es la que esperan herramientas como Scimago Graphica o Tableau.

Decisiones de limpieza:

- **Categorías renombradas:** `So-so` → `Neutral` y `No-response` → `N/A`.
- **Fechas simplificadas al año:** el mes de cada oleada se indica en el subtítulo del gráfico.
- **Formato largo:** una fila por combinación de año y respuesta, en lugar de una columna por categoría.

| Year | Response | Percentage |
| --- | --- | --- |
| 2014 | Good | 19 |
| 2014 | Neutral | 31 |
| 2014 | Bad | 37 |
| 2014 | N/A | 13 |
| 2018 | Good | 26 |
| 2018 | Neutral | 40 |
| 2018 | Bad | 27 |
| 2018 | N/A | 7 |
| 2019 | Good | 34 |
| 2019 | Neutral | 33 |
| 2019 | Bad | 25 |
| 2019 | N/A | 8 |

## 3. Visualización con Scimago Graphica

La propuesta final se ha diseñado íntegramente en **Scimago Graphica**, con estas decisiones de diseño:

- **Gráfico de líneas en lugar de barras agrupadas**, para mostrar la evolución temporal y comparar tendencias.
- **Foco en la categoría clave:** *Good* en verde, porque es la respuesta más favorable y la que crece de forma sostenida (del 19 % al 34 %). El resto va en gris para dar contexto sin restar protagonismo.
- **Etiquetas al final de cada línea**, con el valor más reciente, en lugar de una leyenda aparte. Un punto marca el último dato disponible.
- **Título y subtítulo informativos:** el título indica qué se mide y en qué periodo, y el subtítulo detalla las fechas de cada oleada (mayo 2014, enero 2018, marzo 2019), lo que advierte de la irregularidad de los intervalos.
- **Menos ruido visual:** sin efecto 3D, sin leyenda redundante y con el símbolo `%` una sola vez en el eje vertical.

## Conclusiones

- **El tipo de gráfico condiciona el mensaje.** Las barras agrupadas en 3D fragmentan la lectura; las líneas permiten ver tendencias.
- **El color debe tener significado.** Un código cromático con criterio reduce la carga cognitiva y acelera la interpretación.
- **La escala temporal no debe sesgar.** Representar intervalos irregulares como si fueran iguales distorsiona la importancia de los cambios.
- **El ruido visual resta.** La tridimensionalidad, el exceso de etiquetas o la tipografía inconsistente desvían la atención del mensaje principal.
- **Elegir una visualización es una decisión analítica, no estética.** Depende de la relación que se quiere comunicar: evolución, composición, comparación o distribución.

---

**Autor:** Daniel Amaya Segura · [LinkedIn](https://www.linkedin.com/in/daniel-amaya-segura-6198504a/) · [GitHub](https://github.com/DamayaS)
