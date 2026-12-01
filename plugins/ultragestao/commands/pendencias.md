---
description: Pendências na gestão (todos os PITs com sessões por agendar e as autorizações pendentes da semana)
argument-hint: "[primeiro dia da semana das autorizações AAAA-MM-DD; sem isso, a semana atual]"
---

Levante as pendências na gestão da clínica. Semana pedida: $ARGUMENTS (se vazio, a semana atual).

A semana vale só para as autorizações. Os PITs com sessões por agendar vêm todos, sem filtro de período: não diga que são "da semana".

Chame a tool `guia` do servidor MCP `ultragestao` com `{ "tema": "pit" }` e siga a seção "Pendências da semana" do roteiro que ela devolver. Só relate: este comando não agenda nem altera autorização.
