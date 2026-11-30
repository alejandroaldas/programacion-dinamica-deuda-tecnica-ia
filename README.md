# Programación dinámica contra la deuda técnica de IA en IES

Material reproducible del artículo «Asignación multietapa contra la deuda técnica de IA en IES: programación dinámica y especificación previa» (A. Aldas-Alarcon, Escuela Politécnica Nacional, 2026). Es el artículo final de DIA223, Tópicos Especiales 1: Sistemas de Información 1, presentado en la modalidad B: una propuesta con prueba de concepto.

**Todos los datos son simulados.** Las cifras ilustran qué implican los supuestos del modelo; no son hallazgos empíricos sobre ninguna institución.

## Contenido

| Archivo | Descripción |
|---|---|
| `simulacion_td_bellman.ipynb` | *Notebook* ejecutado con sus salidas. Contiene: el modelo de programación dinámica estocástica, con estado (D, Q, S) y tres acciones que suman la capacidad del equipo; la inducción hacia atrás con la ecuación de Bellman; la verificación del *solver*; la comparación de políticas con 10 000 trayectorias Monte Carlo; la sensibilidad; y el cronograma CPM/PERT. |
| `resultados.json` | Todas las cifras que cita el artículo, tal como las exporta el *notebook*. |

## Cómo reproducir

1. Instala Python 3.13 y luego `numpy==2.5.1` y `matplotlib==3.11.0`. Para ejecutarlo como *notebook*, añade `jupyter`.
2. Ejecuta todas las celdas de `simulacion_td_bellman.ipynb`. La semilla está fijada una sola vez (20261130).
3. La corrida completa tarda unos 10 minutos. Si falla alguna verificación del *solver*, se detiene con un error.
4. Al ejecutarlo fuera del repositorio de la tesis, las figuras y las tablas se escriben en `figures/` y `tables/`, junto al *notebook*. Ahí se escribe también una copia regenerada de `resultados.json`.

## Licencias

- **Código:** las celdas de código de `simulacion_td_bellman.ipynb` se distribuyen bajo la licencia MIT; ver [`LICENSE`](LICENSE).
- **Datos:** `resultados.json`, las salidas del *notebook* (figuras y tablas) y los datos simulados se distribuyen bajo [Creative Commons Atribución 4.0 Internacional (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/); ver [`LICENSE-DATA.txt`](LICENSE-DATA.txt).

Para citar este material, usa el artículo: A. Aldas-Alarcon, «Asignación multietapa contra la deuda técnica de IA en IES: programación dinámica y especificación previa», Escuela Politécnica Nacional, 2026.
