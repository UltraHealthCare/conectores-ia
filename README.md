# Ultra Health Care na sua IA

Use a gestão da sua clínica conversando com a IA que você já usa: ver a agenda, achar horários
livres, acompanhar PITs e autorizações, agendar, remarcar e cadastrar por planilha na implantação.

> **Versão de homologação.** O endereço desta página é do ambiente de testes da Ultra Health Care.
> Ele pode mudar quando a versão definitiva for publicada.

## Comece em 1 minuto

Copie o texto abaixo e cole na sua IA. Ela faz a instalação ou guia você, um passo de cada vez.

```text
Quero usar a UltraGestão (gestão de clínicas da Ultra Health Care) aqui com você.

Se você é o Claude Code: rode no terminal, nesta ordem, `claude plugin marketplace add UltraHealthCare/ultragestao` e `claude plugin install ultragestao@ultrahealthcare`, e confira com `claude plugin list`. Depois me peça para fechar e abrir o Claude Code, digitar /mcp, escolher ultragestao e entrar com o meu login da gestão.

Se você é outra IA: me guie, um passo de cada vez, para adicionar um conector MCP remoto com o endereço https://mcp-beta.ultrahealth.care/gestao (o login é OAuth, sem chave de API).

Não peça a minha senha: eu mesmo entro, na página da Ultra Health Care que vai abrir no navegador.
```

Depois de conectar, faça o primeiro pedido:

```text
Mostre a agenda de hoje da minha clínica.
```

Você entra com o mesmo e-mail e senha da gestão. A senha é digitada só na página da Ultra Health
Care; a IA não vê.

## Produtos

| Produto | Para quê | Situação |
|---|---|---|
| **UltraGestão** | Agenda, pacientes, PIT, autorizações e implantação da clínica | Disponível em homologação |
| **Laudos (UltraFetal)** | Sistema de laudos | Em preparação, sem data definida |

O restante desta página é sobre a UltraGestão.

## Conectar na sua IA

O endereço do conector é o mesmo em todas as ferramentas:

```text
https://mcp-beta.ultrahealth.care/gestao
```

Os nomes de menus abaixo são os da documentação oficial de cada ferramenta e podem aparecer
traduzidos ou mudar. Na dúvida, siga o link de ajuda de cada uma.

### Claude Code (plugin)

É o caminho mais completo: além da conexão, instala os comandos prontos.

1. No terminal, rode:

   ```bash
   claude plugin marketplace add UltraHealthCare/ultragestao
   ```

   ```bash
   claude plugin install ultragestao@ultrahealthcare
   ```

2. Feche e abra o Claude Code.
3. Digite `/mcp`, escolha `ultragestao` e entre com o seu login da gestão no navegador.

Se preferir fazer de dentro do Claude Code, os comandos são `/plugin marketplace add UltraHealthCare/ultragestao`
e `/plugin install ultragestao@ultrahealthcare`.

Ajuda oficial: [plugins](https://code.claude.com/docs/en/discover-plugins) e [MCP](https://code.claude.com/docs/en/mcp).

### Claude (site e aplicativo de computador)

1. Abra **Customize > Connectors** (`claude.ai/customize/connectors`).
2. Clique em **+ Add** e depois em **Add custom connector** (em algumas contas: **Add > Custom > Web**).
3. Dê o nome `UltraGestão`, cole o endereço acima e clique em **Continue** até **Add**.
4. Entre com o seu login da gestão quando a página da Ultra Health Care abrir.
5. Na conversa, clique em **+**, vá em **Connectors** e ligue a UltraGestão.

Em contas Team e Enterprise, quem adiciona o conector é o responsável (Owner) da conta; os demais
só clicam em **Connect**. No plano gratuito cabe um conector personalizado. No celular, use o
conector depois de adicioná-lo pelo site ou pelo aplicativo de computador.

Ajuda oficial: [conectores personalizados](https://support.claude.com/en/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp).

### ChatGPT

Só pelo site (não funciona no celular). Segundo a OpenAI, a conexão completa, com agendamento e
cadastro, está disponível nos planos Business, Enterprise e Edu; no plano Pro, só consultas. Em
contas Business, quem cria a conexão é o administrador.

1. Abra `chatgpt.com/plugins`.
2. Clique no botão **+** e em **Add custom MCP server**.
3. Dê o nome `UltraGestão`, cole o endereço acima em **Connection** e escolha **OAuth** como autenticação.
4. Marque **I understand and want to continue** e clique em **Create as a plugin**.
5. Instale o plugin criado e entre com o seu login da gestão.
6. Na conversa, digite **@** e escolha a UltraGestão.

Ajuda oficial: [servidores MCP personalizados no ChatGPT](https://help.openai.com/en/articles/12584461-developer-mode-apps-and-full-mcp-connectors-in-chatgpt-beta).

### Codex (linha de comando)

```bash
codex mcp add ultragestao --url https://mcp-beta.ultrahealth.care/gestao
```

```bash
codex mcp login ultragestao
```

Ajuda oficial: [MCP no Codex](https://developers.openai.com/codex/mcp).

### VS Code (GitHub Copilot)

1. Abra a paleta de comandos e rode **MCP: Add Server**.
2. Escolha **HTTP (HTTP or Server-Sent Events)** e cole o endereço acima.
3. Dê o nome `ultragestao` e escolha onde salvar.
4. Quando aparecer **Authenticate**, clique e entre com o seu login da gestão.

Ajuda oficial: [servidores MCP no VS Code](https://code.visualstudio.com/docs/copilot/customization/mcp-servers).

### Outras ferramentas

Qualquer ferramenta que aceite **servidor MCP remoto (HTTP) com login OAuth** funciona com o
mesmo endereço. Não é preciso chave de API: o cadastro da ferramenta é automático e o login é o
seu, da gestão.

## O que dá para fazer

Peça em português, do seu jeito. Alguns exemplos:

| Assunto | Exemplo de pedido |
|---|---|
| Agenda do dia | "Como está a agenda de hoje? Separe por profissional." |
| Horários livres | "Quais horários a fonoaudióloga tem livres na semana que vem, à tarde?" |
| Pacientes | "Ache a paciente Helena Duarte e me dê um resumo." |
| Pendências de PIT | "Quais PITs têm sessões por agendar esta semana?" |
| Autorizações | "Quais autorizações de convênio estão pendentes?" |
| Agendar | "Agende a Helena Duarte com a fono toda terça às 14h, por 8 semanas." |
| Remarcar e cancelar | "Remarque a sessão de quinta do Miguel para sexta às 10h." |
| Presença | "Marque presença do Miguel na sessão de hoje às 9h." |
| Implantação | "O que falta configurar para os horários aparecerem na agenda?" |
| Cadastro por planilha | "Importe os profissionais desta planilha." |

Os nomes e dados dos exemplos desta página são fictícios.

### Exemplo: agenda do dia

> **Você:** Como está a agenda de hoje?
>
> **IA:** Hoje, na Unidade Centro, são 14 atendimentos:
> - **Dra. Lívia Prado (fonoaudiologia):** 6 atendimentos, das 8h às 15h. Um cancelado às 11h.
> - **Dr. Caio Mendes (terapia ocupacional):** 8 atendimentos, das 8h às 17h. Uma falta às 9h.
>
> Quer ver os horários que ficaram livres?

### Exemplo: agendar com confirmação

> **Você:** Agende o Miguel Rocha com a Dra. Lívia toda terça às 14h, por 4 semanas, a partir de 08/12.
>
> **IA:** Proposta de agendamento, ainda **não gravada**:
> - Paciente: Miguel Rocha
> - Profissional: Dra. Lívia Prado, fonoaudiologia
> - Sessões: 08/12, 15/12 e 29/12, às 14h
> - Pulada: 22/12, porque a profissional já tem atendimento nesse horário
>
> Posso gravar as 3 sessões?
>
> **Você:** Sim.
>
> **IA:** Pronto, as 3 sessões foram agendadas. A de 22/12 ficou de fora: quer ver outros horários livres nesse dia?

Quando há conflito, a sessão é pulada, nunca mudada de horário por conta própria.

### Exemplo: implantação por planilha

> **Você:** Estou começando a usar a gestão. O que falta configurar?
>
> **IA:** Na Unidade Centro já existem salas e convênios. Faltam profissionais e escalas; sem
> eles, os horários não aparecem na agenda. Você tem uma planilha de profissionais?
>
> **Você:** Tenho, segue a planilha.
>
> **IA:** Li a planilha. Proposta de importação, ainda **não gravada**: 12 profissionais novos
> na Unidade Centro. Posso gravar?
>
> **Você:** Sim.
>
> **IA:** Pronto, os 12 profissionais foram cadastrados. O próximo passo são as escalas.

## Comandos do plugin (Claude Code)

| Comando | O que faz |
|---|---|
| `/ultragestao:agenda-do-dia [AAAA-MM-DD]` | Agenda de um dia, por profissional, com cancelados e faltas. Só consulta |
| `/ultragestao:pendencias [AAAA-MM-DD]` | PITs com sessões por agendar e autorizações pendentes na semana. Só consulta |
| `/ultragestao:implantacao [pedido]` | Confere o que falta na configuração da clínica e cadastra por planilha |

Sem argumento, os dois primeiros usam o dia de hoje e a semana atual. Nas outras ferramentas não
há comandos: é só pedir em português.

## Segurança e permissões

- **A IA faz só o que você já pode fazer na gestão.** Vale o seu perfil, na sua empresa e nas
  suas unidades. O que você não vê na gestão, a IA também não vê.
- **Nada é gravado sem o seu "sim".** Para agendar, remarcar, cancelar, marcar presença ou
  importar, a IA mostra um resumo e espera a sua confirmação.
- **A tela de entrada mostra o que a IA poderá fazer:** consultar, cadastrar e agendar.
- **A IA não exclui atendimentos.** Reserva de sessões de PIT continua sendo feita na tela de
  pré-agendamento da gestão.
- **Dados de paciente são sigilosos.** A IA é orientada a mostrar só o que você pediu, e o CPF
  vem mascarado. O que for consultado passa a fazer parte da conversa na ferramenta de IA que
  você escolheu: use uma conta da clínica, não uma conta pessoal, e não compartilhe a conversa.
- **Cada pessoa usa o próprio login.** Não empreste o seu acesso.

### Como desconectar

| Ferramenta | Como |
|---|---|
| Claude Code | `/mcp`, escolha `ultragestao` e **Clear authentication**. Para remover o plugin: `claude plugin uninstall ultragestao@ultrahealthcare` |
| Claude | **Customize > Connectors**, e **Remove** ao lado da UltraGestão |
| ChatGPT | **Settings > Plugins** |
| Codex | `codex mcp logout ultragestao` e `codex mcp remove ultragestao` |
| VS Code | **MCP: List Servers**, escolha `ultragestao` e **Uninstall** (ou apague a entrada do arquivo de configuração) |

Se alguém saiu da clínica, o administrador desativa o acesso da pessoa na gestão: a conexão da IA
para de funcionar junto.

## Problemas comuns

| O que aparece | O que fazer |
|---|---|
| "Não encontrado, ou você não tem acesso" | O registro não existe ou é de outra empresa ou unidade. Confira o nome e a unidade. Se deveria ter acesso, fale com o administrador da clínica |
| "Seu perfil nesta empresa não permite..." | A área não está liberada no seu perfil. Quem libera é o administrador da clínica. A mudança pode levar 1 minuto para valer |
| "Esta conexão só tem permissão de leitura" | Desconecte e conecte de novo a UltraGestão na sua IA |
| A IA consulta, mas não oferece agendar | A ferramenta ou o seu plano pode estar limitado a consultas. Nesse caso, grave pela gestão |
| "Você não tem acesso ativo à gestão" | Fale com o administrador da clínica |
| Pede login de novo, ou parou de responder | A sessão venceu. Reconecte: no Claude Code, `/mcp` e `ultragestao`; nas outras, remova e adicione o conector |
| A lista veio cortada | As listas vêm de 20 em 20 e os períodos têm no máximo 31 dias. Peça "mostre mais" ou um período menor |
| A IA não tem certeza se gravou | Peça para ela conferir a agenda antes de tentar de novo |

## Suporte

Fale com o suporte da Ultra Health Care pelos canais de atendimento de sempre.
