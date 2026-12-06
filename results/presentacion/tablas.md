## Tabla 1 — Filtros de calidad del protocolo (diapositiva 8)

| Filtro propuesto | Qué habría ocurrido | Decisión tomada |
|---|---|---|
| confidence_score ≥ 7 | Los targets de línea celular reciben 1 por diseño de ChEMBL: se habría eliminado casi toda la evidencia de citotoxicidad | Sustituido por tipo de ensayo y tipo de target |
| standard_relation = "=" | Solo 128 inactivos frente a 26.277 activos (desbalance 205:1), al excluir los valores censurados que constituyen el 93 % de los inactivos reales | Ampliado para incluir ">" y ">=" |
| assay_type B o F | El 96,6 % de los ensayos ya lo cumplía (muestra de 1.500) | Verificado a posteriori: redundante |

## Tabla 2 — Validación contra medición experimental (diapositiva 11)

| Compuesto | Endpoint | pX medido | Potencia | Probabilidad predicha |
|---|---|---|---|---|
| Pyrogallol | Antioxidante | 4,90 | Baja | 0,323 |
| 3,4-Dihydroxybenzaldehyde | Antioxidante | 4,89 | Baja | 0,310 |
| Caffeic acid | Antioxidante | 4,74 | Baja | 0,597 |
| Pyrocatechol | Antioxidante | 4,61 | Baja | 0,190 |
| 3,4-Dihydroxybenzaldehyde | Antiproliferativo | 5,00 | Moderada | 0,371 |
| p-Coumaric acid | Antiproliferativo | 4,50 | Baja | 0,145 |
| 4-Hydroxybenzaldehyde | Antiproliferativo | 4,50 | Baja | 0,238 |
| 4-Hydroxybenzoic acid | Antiproliferativo | 4,00 | Inactivo | 0,119 |

Correlación de rangos: +0,427 (antioxidante, n = 11) y +0,434 (antiproliferativo, n = 9).
