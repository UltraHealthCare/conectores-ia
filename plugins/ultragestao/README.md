# UltraGestão para o Claude

Conecta o Claude à gestão da sua clínica na Ultra Health Care: agenda, pacientes, PIT,
autorizações, cadastros e implantação.

> **Versão de homologação.** Este plugin aponta para o ambiente de testes
> (`https://mcp-beta.ultrahealth.care/gestao`).

## Instalar (Claude Code)

```
/plugin install ultragestao --marketplace UltraHealthCare/ultragestao
```

## Comandos

| Comando | O que faz |
|---|---|
| `/ultragestao:agenda-do-dia [AAAA-MM-DD]` | Agenda de um dia, por profissional. Só consulta |
| `/ultragestao:pendencias [AAAA-MM-DD]` | PITs com sessões por agendar e autorizações pendentes. Só consulta |
| `/ultragestao:implantacao [pedido]` | Confere o que falta na configuração da clínica e cadastra por planilha |

Você também pode pedir em português, sem comando.

## Como funciona

- O acesso é pelo seu login da gestão. Na primeira vez, o Claude abre a página de entrada e você
  escolhe o que autorizar: leitura e, se quiser, cadastro e agendamento.
- Você só vê e altera o que o seu perfil já permite na gestão.
- Nada é gravado sem a sua confirmação: o Claude mostra um resumo e espera o seu "sim".
