---
description: Implantação da clínica na gestão (diagnóstico e cadastro por planilha de unidades, modalidades, procedimentos, salas, profissionais, convênios, planos, preços, pacientes e escalas)
argument-hint: "[unidade ou o que você quer cadastrar]"
---

Ajude na implantação da clínica na gestão. Pedido: $ARGUMENTS (se vazio, comece pelo diagnóstico).

Chame a tool `guia` do servidor MCP `ultragestao` com `{ "tema": "implantacao" }` e siga o roteiro que ela devolver. Nada é gravado sem mostrar o resumo da proposta e receber o "sim" do usuário. Cadastro que já existe não é alterado por aqui.
