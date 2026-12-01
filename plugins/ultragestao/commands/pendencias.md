---
description: Pendências da semana na gestão (sessões de PIT por agendar e autorizações pendentes)
argument-hint: "[primeiro dia da semana AAAA-MM-DD; sem isso, a semana atual]"
---

Levante as pendências da semana na gestão da clínica. Semana pedida: $ARGUMENTS (se vazio, a semana atual).

Chame a tool `guia` do servidor MCP `ultragestao` com `{ "tema": "pit" }` e siga a seção "Pendências da semana" do roteiro que ela devolver. Só relate: este comando não agenda nem altera autorização.
