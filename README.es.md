# Líneas de tiempo históricas · Estimador de ritmo y descanso · ARA 3768

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="logo">

**Estima el ritmo en períodos históricos: totales de actividad y descanso, parte activa del día e índice de esfuerzo desde tus horas.** Crystal, local-first, trilingual (EN/PT/ES).

## Qué hace

Estima el ritmo en períodos históricos: totales de actividad y descanso, parte activa del día e índice de esfuerzo desde tus horas. La demo es offline y determinista: misma entrada, misma salida, siempre.

- Activo más descanso rara vez suma 24: el resto es comida, traslado y vida.
- El total de descanso es el número a proteger primero cuando la agenda aprieta.
- El índice de esfuerzo es una estimación de planificación, no una medida médica.
- Los ciclos de sueño duran en promedio unos 90 minutos, con amplia variación personal.

![Captura de la interfaz](assets/print.png)

## Cómo ejecutarlo

Necesitas [Crystal](https://crystal-lang.org/install/) 1.10+ (sin shards, solo stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Luego abre <http://127.0.0.1:37680> — EN by default, PT/ES in the selector (preference saved).

## Ejemplo real (demo determinista)

Entradas (see `exemplo/entrada.json`):

- **Horas activas por día** = `5.0`
- **Días** = `90.0`
- **Horas de descanso por día** = `8.0`
- **Intensidad (1-10)** = `5.0`

Salidas:

- **Horas activas totales**: `450.0`
- **Horas de descanso totales**: `720.0`
- **Parte activa del día (%)**: `20.83`
- **Índice de esfuerzo**: `115.0`

```console
$ ./bin/ara3768 demo
History Timelines Rhythm & Rest Estimator
{"agent": "ara3768", "name": "History Timelines Rhythm & Rest Estimator", "inputs": [5.0, 90.0, 8.0, 5.0], "result": [450.0, 720.0, 20.83, 115.0]}
$ ./bin/ara3768 calculate 5.0 90.0 8.0 5.0 3
```

![Cifra principal por variante](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3768","port":37680}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitectura

Programa Crystal único: núcleo de cálculo puro, CLI y `HTTP::Server` de la stdlib solo en `127.0.0.1`. La página trilingüe (EN por defecto, PT, ES, preferencia guardada en `localStorage`) va incrustada en el binario; la misma fórmula corre en el navegador, la CLI y `POST /api/calculate`, y las specs fijan los tres a los mismos números.

## Privacidad

Local y privado: sin cuenta, sin nube, sin telemetría, sin peticiones externas. Tus números nunca salen de esta máquina.

## Límites honestos

Ayuda de planificación, no reloj en vivo: este agente no tiene sincronización de calendario, base de zonas horarias ni datos en vivo: cada período, ciclo, zona y hora es un número que escribes, y la demo usa fechas fijas (día del año inicial 15, hora 9) para resultados deterministas sin conexión. El cálculo de fechas es conteo gregoriano proléptico en el modelo declarado; feriados reales, horario de verano, calendarios históricos y astronomía piden fuentes oficiales.

## Pruebas

`make check` corre `crystal tool format --check`, `crystal spec` (matemática del núcleo, variante, validación, página trilingüe, READMEs enlazados, gráfico determinista), la demo, diff del gráfico y build limpio.

## Licencia

MIT © 2026 allyxzs. Part of the ARA family (37xx · Time, Calendars & Cycles).
