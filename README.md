# Equipo 2 — Proyecto Módulo 4: pronóstico jerárquico reconciliado

Proyecto del Módulo 4 del curso de Forecasting de Series de Tiempo (ITESO).
Pronosticamos 12 meses (diciembre de 2025 a noviembre de 2026) de las 12 series
de una jerarquía de ventas mensuales: el total, 3 categorías y 8 familias.

**Pregunta central:** ¿conviene pronosticar cada nivel por separado y reconciliar,
o basta con pronosticar las familias y sumar?

## Integrantes

- Diana Fernanda Barbosa Dueñas
- Paulo Alejandro Benavides Murillo
- Gibran Leonardo Chávez González
- Diego Dueñas Martín

## Entregables

| Archivo | Contenido |
|---|---|
| `proyecto_m4.qmd` | Presentación RevealJS con todo el análisis y las notas del orador |
| `proyecto_m4.html` | Render autocontenido del `.qmd` (15 diapositivas; tecla `S` para las notas) |
| `equipo_2.RData` | Pronóstico final: objeto `equipo_2`, un fable con el modelo `"equipo_2"`, 12 series × 12 meses (144 filas) |
| `datos/ventas_familia_train.RData` | Datos recibidos: ventas mensuales por familia, enero de 2021 a noviembre de 2025 |
| `_quarto.yml` | Configuración compartida de Quarto |

## Jerarquía

- **Mostrador:** Carnes frías, Quesos
- **Preparados:** Charolas, Bocatas
- **Abarrotes:** Snacks y dulces, Despensa, Panadería, Bebidas

## Enfoque final

`ARIMA(total)` automático en cada una de las 12 series, reconciliado con
`min_trace(method = "mint_shrink")` y reajustado con los 59 meses de datos.

```r
equipo_2 <- ventas_jer |>
  model(base = ARIMA(total)) |>
  reconcile(equipo_2 = min_trace(base, method = "mint_shrink")) |>
  forecast(h = 12) |>
  filter(.model == "equipo_2")
```

La regla de selección se fijó antes de ver la prueba: el enfoque reconciliado con
menor MASE del concurso en validación cruzada dentro del entrenamiento
(`stretch_tsibble()`, 6 orígenes, horizonte 12).

| Enfoque | MASE concurso, CV | MASE concurso, prueba |
|---|---|---|
| **ARIMA + MinT shrink (final)** | **0.861** | **1.168** |
| ARIMA + bottom-up | 0.915 | 1.172 |
| Benchmark (SNAIVE + bottom-up) | 1.122 | 1.505 |

En la prueba (diciembre de 2024 a noviembre de 2025) el enfoque final mejora al
benchmark en 22.4%. La métrica del concurso es el MASE promedio, sin ponderar,
de las 11 series que no son el total.

## Cómo reproducir

Requisitos: R (probado con 4.6.1), Quarto (probado con 1.10.18) y los paquetes
de CRAN `tidyverse`, `fpp3` y `knitr`.

```bash
quarto render proyecto_m4.qmd
```

El render tarda unos 2 minutos, no usa caché, ejecuta `validar_entrega()` y
vuelve a generar `proyecto_m4.html` y `equipo_2.RData`.

## Referencia del curso

Material y convenciones del curso: <https://pbenavidesh.github.io/narsil>

## Licencia

Ver [`LICENSE`](./LICENSE).
