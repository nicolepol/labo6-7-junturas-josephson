# Mediciones con lazo de Nb (filtro ambiente + criogénico)

Todo lo que tiene que ver con medir el filtro criogénico cerrando dos canales
con un alambre de Nb en el portamuestras:

generador (50 Ω) → ambiente → crio → lazo de Nb → crio → ambiente → analizador (50 Ω)

## Notebooks

| Notebook | Qué hace |
|---|---|
| `../programar/barrido_automatico.ipynb` | Mide: barrido en frecuencia generador Picotest G5100A + analizador Keysight N9021B. Queda en `programar/` porque también se usa para el filtro ambiente solo. Las pruebas chicas se guardan como `barrido_prueba_N`. |
| `medir_diferencial_dpo7104.ipynb` | Mide: CH1 − CH2 con el osciloscopio Tektronix DPO7104 por LAN (señal diferencial entre + y −), guarda `datos.csv`, `ajustes.json` y `grafico.png`. Incluye chequeo de rechazo de modo común. |
| `simulaciones/cadena_completa_lazo_nb.ipynb` | Simulación de la cadena completa (modo malla y diferencial, con y sin crio, R del Nb de 0 a 1000 Ω). |
| `simulaciones/conexiones_lazo_nb.ipynb` | Simulación de las dos formas de cerrar el lazo: + con − del mismo canal (líneas 3-4) o + con + y − con − de dos canales (3-11, 4-12). |

## Datos

Cada carpeta tiene un `sweep_f_test_<f>kHz.csv` por frecuencia (columnas
`Frequency`, `Amplitude` en dBm).

- `datos/2026-11-19/`: `barrido_FILTROAMByCRIO…_194402` y `…_194827`, 50
  frecuencias de 43 Hz a 500 kHz. Se midieron después de los barridos del
  ambiente solo del mismo día (`barrido_FILTROAMB…`, que quedaron en
  `Barridos rueba/`).
- `datos/2026-11-26/`:
  - `barrido_FILTROAMByCRIO1…_175543` (43 Hz a 500 kHz) y
    `barrido_FILTROAMByCRIO(dia2)…_180222` (43 Hz a 1 MHz).
  - Pruebas chicas de 30 frecuencias, 43 Hz a 5 MHz: `barrido_prueba_1`,
    `barrido_1-5_prueba1`, `barrido_1-6_11`, `barrido_1-5(2y6atierra)_prueba1`,
    `barrido_1-6(2y5atierra)_prueba1`. Los números son las líneas usadas;
    "(2y6atierra)" quiere decir que las líneas 2 y 6 estaban a tierra.

## Primera mirada a los datos (estimación aproximada, sin restar la línea de base)

Pico en f_test; la "f_c" es la primera frecuencia que cae 3 dB respecto de
la de baja frecuencia, con la grilla gruesa del barrido.

| Barrido | Baja f (dBm) | f_c aprox. (Hz) | a 10 kHz (dBm) |
|---|---:|---:|---:|
| FILTROAMByCRIO 19/11 194402 | −27,8 | ~160 | −56 |
| FILTROAMByCRIO 19/11 194827 | −21,3 | ~200 | −50 |
| FILTROAMByCRIO1 26/11 | −21,3 | ~200 | −50 |
| FILTROAMByCRIO(dia2) 26/11 | −27,5 | ~180 | −56 |
| prueba_1, 1-5, 1-6 (26/11) | −27,9 | ~215 | −56 |
| 1-5 / 1-6 con 2 y 5/6 a tierra | −34,5 | ~720 | −57 |

Ojo: muchas curvas se aplanan cerca de −56 a −62 dBm, que puede ser el piso
de medición y no el filtro. Falta un notebook de análisis que compare esto con
la simulación (que con 15/1 da f_c ≈ 932 Hz con crio).
