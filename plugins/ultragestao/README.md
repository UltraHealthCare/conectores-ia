# UltraGestão para o Claude Code

> [!WARNING]
> **Ambiente de homologação, com dados de teste. Não é a versão final.** Este plugin aponta para `https://mcp-beta.ultrahealth.care/gestao`.
> O acesso é liberado pela Ultra Health Care: só entra quem ela habilitou para o teste. O
> endereço vai mudar quando a versão definitiva for publicada, e quem conectou agora vai
> precisar conectar de novo.

Conecta o Claude Code à gestão da sua clínica na Ultra Health Care: agenda, pacientes, PIT,
autorizações e implantação.

Exemplos de uso, segurança, problemas comuns e o passo a passo para outras IAs (Claude no site,
ChatGPT) estão na [página principal](../../README.md).

## Instalar

No terminal (precisa do `git` instalado):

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
| `/ultragestao:pendencias [AAAA-MM-DD]` | Todos os PITs com sessões por agendar e as autorizações pendentes da semana. Só consulta |
| `/ultragestao:implantacao [pedido]` | Confere o que falta na configuração da clínica e cadastra por planilha: unidades, modalidades, procedimentos, salas, profissionais, convênios, planos, preços, pacientes e escalas |

Você também pode pedir em português, sem comando.

## Como funciona

- O acesso é pelo seu login da gestão. Na primeira vez, o Claude abre a página de entrada, que
  mostra o que a IA vai poder fazer: consultar, cadastrar e agendar.
- Você só vê e altera o que o seu perfil já permite na gestão, na sua empresa e nas suas unidades.
- Nada é gravado sem a sua confirmação: o Claude mostra um resumo e espera o seu "sim".
- A IA não exclui atendimentos, não altera cadastro que já existe e não reserva sessões de PIT.

## Atualizar, sair e remover

| Para | Faça |
|---|---|
| Atualizar o plugin | `claude plugin update ultragestao@ultrahealthcare` e reinicie o Claude Code |
| Sair da conta da gestão | `/mcp`, escolha `ultragestao` e **Clear authentication** |
| Remover o plugin | `claude plugin uninstall ultragestao@ultrahealthcare` |
