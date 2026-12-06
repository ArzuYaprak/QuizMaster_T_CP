# QuizMaster TCP

Python terminal quiz using a TCP client, a game server and a separate lifeline server.

**Türkçe:** İstemci, yarışma sunucusu ve joker sunucusundan oluşan TCP tabanlı Python bilgi yarışması.

## Technology

Python · socket · JSON · Standard library

## What it demonstrates

- Load multiple-choice questions from JSON.
- Exchange questions and answers over localhost TCP sockets.
- Use audience and fifty-fifty lifelines through a separate service.

## Getting started

Use Python 3. From the repository root, launch three terminals in this order:

```sh
# Terminal 1
python joker.py
```

```sh
# Terminal 2
python server.py
```

```sh
# Terminal 3
python client.py
```

The game server listens on `127.0.0.1:4337`; the lifeline server listens on `127.0.0.1:4338`. Keep `questions.json` in the working directory.

## Code map

- [`server.py`](<server.py>): game loop and lifeline requests
- [`joker.py`](<joker.py>): lifeline service
- [`client.py`](<client.py>): terminal client
- [`questions.json`](<questions.json>): question bank

## Current scope

A localhost networking exercise for one game session. The protocol uses simple socket reads and is not a production messaging protocol.
