# UltraFetal para o Claude Code

Conecta o Claude Code aos laudos do UltraFetal da Ultra Health Care: exames, laudos e configuração
de formulários. **Só consulta:** nada é alterado no UltraFetal.

Exemplos, segurança e o passo a passo para outras IAs (Claude no site, ChatGPT) estão na
[página principal](../../README.md#conectar-na-sua-ia).

## Instalar

No terminal (precisa do `git` instalado):

```bash
claude plugin marketplace add UltraHealthCare/conectores-ia
```

```bash
claude plugin install ultrafetal@ultrahealthcare
```

Depois:

1. Feche e abra o Claude Code.
2. Digite `/mcp`, escolha `ultrafetal` e entre com a sua conta do UltraFetal no navegador.
3. Peça: "Quais exames a minha clínica fez hoje?"

## Comandos

| Comando | O que faz |
|---|---|
| `/ultrafetal:exames-do-dia [AAAA-MM-DD]` | Lista os exames de um dia da clínica |
| `/ultrafetal:conferir-laudo [paciente ou exame]` | Acha o exame e confere o que vai para a impressão, seção por seção |
| `/ultrafetal:formulario [formulário ou campo]` | Mostra como um campo está configurado para a clínica e por que aparece (ou não) no laudo |

Você também pode pedir em português, sem comando.

## Como funciona

- O acesso é pela sua conta do UltraFetal. Na primeira vez, o Claude abre a página de entrada da
  Ultra Health Care, que mostra o que a IA vai poder fazer: consultar exames, laudos e formulários.
- Você só vê as clínicas liberadas para você no UltraFetal.
- A IA não altera exame, laudo nem formulário: quando algo precisa mudar, ela diz o quê e onde.

## Atualizar, sair e remover

| Para | Faça |
|---|---|
| Atualizar o plugin | `claude plugin update ultrafetal@ultrahealthcare` e reinicie o Claude Code |
| Sair da conta | `/mcp`, escolha `ultrafetal` e **Clear authentication** |
| Remover o plugin | `claude plugin uninstall ultrafetal@ultrahealthcare` |
