# Códigos e cifras · Gerador de desafios · ARA 3393

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="logo">

**Gera desafios determinísticos de códigos de letras com pontuação, tempo e alvo por semente.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Gera desafios determinísticos de códigos de letras com pontuação, tempo e alvo por semente. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Mesma semente, mesmo desafio: revanche justa para todos.
- Dificuldade multiplica a pontuação, não só o orgulho.
- Pontos por minuto premiam velocidade calma, não pânico.
- Mude um dígito da semente e veja o alvo pular.

![Print da interface](assets/print.png)

## Como rodar

Você precisa do [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:33930> — EN by default, PT/ES in the selector (preference saved).

## Exemplo real (demo determinística)

Entradas (see `exemplo/entrada.json`):

- **Semente (qualquer número)** = `7.0`
- **Dificuldade (1-5)** = `3.0`
- **Questões** = `10.0`
- **Minutos por questão** = `2.0`

Saídas:

- **Alvo da semente**: `792.0`
- **Pontuação máxima**: `300.0`
- **Tempo total (min)**: `20.0`
- **Pontos por minuto**: `15.0`

```console
$ ./bin/ara3393 demo
Codes & Ciphers Challenge Generator
{"agent": "ara3393", "name": "Codes & Ciphers Challenge Generator", "inputs": [7.0, 3.0, 10.0, 2.0], "result": [792.0, 300.0, 20.0, 15.0]}
$ ./bin/ara3393 calculate 7.0 3.0 10.0 2.0 3
```

![Figura principal por variante](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3393","port":33930}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e no `POST /api/calculate`, e os specs prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Seus números nunca saem desta máquina.

## Limites honestos

É um auxílio lúdico de aprendizagem: as fórmulas são exatas para o modelo mostrado (passos aritméticos, ajuste quadrático de padrão, geometria de quadrado/círculo), mas padrões reais podem quebrar o modelo. Probabilidade aqui é para dados, moedas e brincadeira em sala — nunca dica de aposta. Confira resultados surpreendentes à mão; é aí que mora o aprendizado.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo, variante, validação, página trilíngue, READMEs linkados, gráfico determinístico), a demo, diff do gráfico e build limpo.

## Licença

MIT © 2026 allyxzs. Part of the ARA family (33xx · Living Math & Patterns).
