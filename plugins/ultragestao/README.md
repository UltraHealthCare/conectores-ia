# UltraGestão para o Claude Code

Conecta o Claude à gestão da sua clínica na Ultra Health Care: agenda, pacientes, PIT,
autorizações e implantação.

> **Versão de homologação.** Este plugin aponta para o ambiente de testes da Ultra Health Care
> (`https://mcp-beta.ultrahealth.care/gestao`). O endereço pode mudar quando a versão definitiva
> for publicada.

Usa outra IA (Claude no site, ChatGPT, Codex, VS Code)? Veja o passo a passo na
[página principal](../../README.md#conectar-na-sua-ia).

## Instalar

O jeito mais simples: cole este pedido no Claude Code.

```text
Instale o plugin UltraGestão no Claude Code para mim. Rode no terminal, nesta ordem: `claude plugin marketplace add UltraHealthCare/ultragestao` e depois `claude plugin install ultragestao@ultrahealthcare`. Confira com `claude plugin list`. No fim, me diga em português para fechar e abrir o Claude Code, digitar /mcp, escolher ultragestao e entrar com o meu login da gestão. Não peça a minha senha: o login é feito por mim, no navegador.
```

Ou faça você mesmo, no terminal:

```bash
claude plugin marketplace add UltraHealthCare/ultragestao
```

```bash
claude plugin install ultragestao@ultrahealthcare
```

Depois:

1. Feche e abra o Claude Code.
2. Digite `/mcp`, escolha `ultragestao` e entre com o seu login da gestão no navegador.
3. Peça: "Mostre a agenda de hoje da minha clínica."

## Comandos

| Comando | O que faz |
|---|---|
| `/ultragestao:agenda-do-dia [AAAA-MM-DD]` | Agenda de um dia, por profissional, com cancelados e faltas. Só consulta |
| `/ultragestao:pendencias [AAAA-MM-DD]` | PITs com sessões por agendar e autorizações pendentes na semana. Só consulta |
| `/ultragestao:implantacao [pedido]` | Confere o que falta na configuração da clínica e cadastra por planilha |

Exemplos:

```text
/ultragestao:agenda-do-dia 2026-12-08
```

```text
/ultragestao:pendencias
```

```text
/ultragestao:implantacao quero cadastrar os profissionais por planilha
```

Você também pode pedir em português, sem comando: "quais horários a fono tem livres amanhã?",
"remarque a sessão de quinta do Miguel para sexta às 10h". Mais exemplos na
[página principal](../../README.md#o-que-dá-para-fazer).

## Como funciona

- O acesso é pelo seu login da gestão. Na primeira vez, o Claude abre a página de entrada, que
  mostra o que a IA vai poder fazer: consultar, cadastrar e agendar.
- Você só vê e altera o que o seu perfil já permite na gestão, na sua empresa e nas suas unidades.
- Nada é gravado sem a sua confirmação: o Claude mostra um resumo e espera o seu "sim".
- A IA não exclui atendimentos, e a reserva de sessões de PIT continua na tela de pré-agendamento
  da gestão.

## Atualizar, desconectar e remover

| Para | Faça |
|---|---|
| Atualizar o plugin | `claude plugin marketplace update ultrahealthcare` |
| Sair da conta da gestão | `/mcp`, escolha `ultragestao` e **Clear authentication** |
| Remover o plugin | `claude plugin uninstall ultragestao@ultrahealthcare` |

Problemas? Veja [Problemas comuns](../../README.md#problemas-comuns).
