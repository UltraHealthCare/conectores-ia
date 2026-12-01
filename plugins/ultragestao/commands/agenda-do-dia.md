---
description: Agenda de um dia na gestão (atendimentos por profissional, cancelados e faltas)
argument-hint: "[data AAAA-MM-DD; sem isso, hoje]"
---

Monte a agenda do dia na gestão da clínica. Dia pedido: $ARGUMENTS (se vazio, hoje).

Chame a tool `guia` do servidor MCP `ultragestao` com `{ "tema": "agenda" }` e siga a seção "Ver a agenda de um dia" do roteiro que ela devolver. Não grave nada: este comando só consulta.
