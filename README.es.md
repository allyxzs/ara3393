# Códigos y cifrados · Generador de desafíos · ARA 3393

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="logo">

**Genera desafíos deterministas de códigos de letras con puntuación, tiempo y objetivo por semilla.** Crystal, local-first, trilingual (EN/PT/ES).

## Qué hace

Genera desafíos deterministas de códigos de letras con puntuación, tiempo y objetivo por semilla. La demo es offline y determinista: misma entrada, misma salida, siempre.

- Misma semilla, mismo desafío: revancha justa para todos.
- La dificultad multiplica la puntuación, no solo el orgullo.
- Los puntos por minuto premian la velocidad tranquila, no el pánico.
- Cambia un dígito de la semilla y mira saltar el objetivo.

![Captura de la interfaz](assets/print.png)

## Cómo ejecutarlo

Necesitas [Crystal](https://crystal-lang.org/install/) 1.10+ (sin shards, solo stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Luego abre <http://127.0.0.1:33930> — EN by default, PT/ES in the selector (preference saved).

## Ejemplo real (demo determinista)

Entradas (see `exemplo/entrada.json`):

- **Semilla (cualquier número)** = `7.0`
- **Dificultad (1-5)** = `3.0`
- **Preguntas** = `10.0`
- **Minutos por pregunta** = `2.0`

Salidas:

- **Objetivo de la semilla**: `792.0`
- **Puntuación máxima**: `300.0`
- **Tiempo total (min)**: `20.0`
- **Puntos por minuto**: `15.0`

```console
$ ./bin/ara3393 demo
Codes & Ciphers Challenge Generator
{"agent": "ara3393", "name": "Codes & Ciphers Challenge Generator", "inputs": [7.0, 3.0, 10.0, 2.0], "result": [792.0, 300.0, 20.0, 15.0]}
$ ./bin/ara3393 calculate 7.0 3.0 10.0 2.0 3
```

![Cifra principal por variante](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3393","port":33930}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitectura

Programa Crystal único: núcleo de cálculo puro, CLI y `HTTP::Server` de la stdlib solo en `127.0.0.1`. La página trilingüe (EN por defecto, PT, ES, preferencia guardada en `localStorage`) va incrustada en el binario; la misma fórmula corre en el navegador, la CLI y `POST /api/calculate`, y las specs fijan los tres a los mismos números.

## Privacidad

Local y privado: sin cuenta, sin nube, sin telemetría, sin peticiones externas. Tus números nunca salen de esta máquina.

## Límites honestos

Es una ayuda lúdica de aprendizaje: las fórmulas son exactas para el modelo mostrado (pasos aritméticos, ajuste cuadrático de patrón, geometría de cuadrado/círculo), pero los patrones reales pueden romper el modelo. La probabilidad aquí es para dados, monedas y juego en clase: nunca consejo de apuestas. Verifica los resultados sorprendentes a mano; ahí está el aprendizaje.

## Pruebas

`make check` corre `crystal tool format --check`, `crystal spec` (matemática del núcleo, variante, validación, página trilingüe, READMEs enlazados, gráfico determinista), la demo, diff del gráfico y build limpio.

## Licencia

MIT © 2026 allyxzs. Part of the ARA family (33xx · Living Math & Patterns).
