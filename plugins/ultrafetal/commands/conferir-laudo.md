---
description: Confere o laudo de um exame no UltraFetal (o que vai para a impressão e o valor de cada campo)
argument-hint: "[paciente (primeiro nome, prontuário ou CPF) ou o exame, e o que conferir]"
---

Confira um laudo no UltraFetal. Pedido: $ARGUMENTS (se vazio, pergunte de qual paciente ou exame).

Chame a tool `guia` do servidor MCP `ultrafetal` com `{ "tema": "conferir_laudo" }` e siga o roteiro que ela devolver. Só consulte: este servidor não altera exame nem laudo. Mostre só o que foi pedido; dados de paciente são sigilosos.
