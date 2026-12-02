# Ultra Health Care na sua IA

Use os sistemas da Ultra Health Care conversando com a IA que você já usa (Claude, ChatGPT e
outras).

| Produto | Para quê | Endereço do conector |
|---|---|---|
| **UltraGestão** | Agenda, pacientes, PIT, autorizações e implantação da clínica | `https://mcp.ultrahealth.care/gestao` |
| **UltraFetal** | Exames, laudos e configuração de formulários, só consulta | `https://mcp.ultrahealth.care/laudo` |

**Use a conta de IA da clínica, não uma conta pessoal.**

Esta página começa pela UltraGestão. O UltraFetal tem a [seção própria](#ultrafetal-laudos).

## Comece em 1 minuto

Copie o texto abaixo e cole na sua IA. Ela faz a instalação ou guia você, um passo de cada vez.
Para o UltraFetal, use o [texto da seção dele](#ultrafetal-laudos).

```text
Quero usar a UltraGestão (gestão de clínicas da Ultra Health Care) aqui com você.

Se você é o Claude Code: rode no terminal, nesta ordem, `claude plugin marketplace add UltraHealthCare/conectores-ia` e `claude plugin install ultragestao@ultrahealthcare`, e confira com `claude plugin list`. Depois me peça para fechar e abrir o Claude Code, digitar /mcp, escolher ultragestao e entrar com o meu login da gestão.

Se você é outra IA: me guie, um passo de cada vez, para adicionar um conector pelo endereço https://mcp.ultrahealth.care/gestao (é um servidor MCP remoto; o login é feito por mim, sem chave de API).

Não peça a minha senha: eu mesmo entro, na página da Ultra Health Care que vai abrir no navegador.
```

Prefere fazer você mesmo? Vá direto para [Claude](#claude-site-e-aplicativo-de-computador) ou
[ChatGPT](#chatgpt).

Depois de conectar, faça o primeiro pedido:

```text
Mostre a agenda de hoje da minha clínica.
```

Você entra com o mesmo e-mail e senha da gestão. A senha é digitada só na página da Ultra Health
Care; a IA não vê.

## Conectar na sua IA

Em contas de empresa, quem adiciona o conector é o administrador da conta de IA da clínica, uma
vez só. Os demais só entram com o próprio login da gestão.

O endereço do conector é o mesmo em todas as ferramentas:

```text
https://mcp.ultrahealth.care/gestao
```

Quem conectou durante a fase de testes precisa conectar de novo: remova o conector antigo e
adicione este endereço. No Claude Code, basta atualizar o plugin
(`claude plugin update ultragestao@ultrahealthcare`) e entrar de novo pelo `/mcp`.

Os nomes de menus abaixo são os da ajuda oficial de cada ferramenta e podem aparecer traduzidos
ou mudar. Na dúvida, siga o link de ajuda de cada uma.

### Claude (site e aplicativo de computador)

1. Abra **Customize > Connectors** (`claude.ai/customize/connectors`).
2. Clique em **+ Add** e depois em **Add custom connector**.
3. Dê o nome `UltraGestão`, cole o endereço acima e clique em **Continue** até **Add**.
4. Entre com o seu login da gestão quando a página da Ultra Health Care abrir.

Na conversa, clique em **+**, vá em **Connectors** e ligue a UltraGestão.

Em contas Team e Enterprise, o administrador adiciona em **Organization settings > Connectors**
(**Add > Custom > Web**) e os demais só clicam em **Connect**. No plano gratuito cabe um conector
personalizado. No celular, use o conector depois de adicioná-lo pelo site ou pelo aplicativo de
computador.

Ajuda oficial: [conectores personalizados no Claude](https://support.claude.com/en/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp).

### ChatGPT

Só pelo site (não funciona no celular). Segundo a OpenAI, a conexão completa, com agendamento e
cadastro, está disponível nos planos Business, Enterprise e Edu; no plano Pro, só consultas.

1. Abra `chatgpt.com/plugins`.
2. Clique no botão **+** e em **Add custom MCP server**.
3. Dê o nome `UltraGestão`, cole o endereço acima em **Connection** e escolha **OAuth** como autenticação.
4. Marque **I understand and want to continue**, clique em **Create as a plugin** e instale o plugin criado.
5. Entre com o seu login da gestão.

Na conversa, digite **@** e escolha a UltraGestão.

Ajuda oficial: [servidores MCP personalizados no ChatGPT](https://help.openai.com/en/articles/12584461-developer-mode-apps-and-full-mcp-connectors-in-chatgpt-beta).

### Para quem é de TI: terminal e editor

Estas três são ferramentas de programador. A recepção não precisa delas.

#### Claude Code (plugin)

Além da conexão, instala os comandos prontos. Precisa do `git` instalado no computador.

1. No terminal, rode:

   ```bash
   claude plugin marketplace add UltraHealthCare/conectores-ia
   ```

   ```bash
   claude plugin install ultragestao@ultrahealthcare
   ```

2. Feche e abra o Claude Code.
3. Digite `/mcp`, escolha `ultragestao` e entre com o seu login da gestão no navegador.

De dentro do Claude Code, os comandos são `/plugin marketplace add UltraHealthCare/conectores-ia`
e `/plugin install ultragestao@ultrahealthcare`.

Ajuda oficial: [plugins](https://code.claude.com/docs/en/discover-plugins) e [MCP](https://code.claude.com/docs/en/mcp).

#### Codex (linha de comando)

```bash
codex mcp add ultragestao --url https://mcp.ultrahealth.care/gestao
```

```bash
codex mcp login ultragestao
```

Ajuda oficial: [MCP no Codex](https://learn.chatgpt.com/docs/extend/mcp?surface=cli).

#### VS Code (GitHub Copilot)

1. Rode o comando **Chat: Open Customizations** e escolha **MCP Servers**.
2. Clique em **Add Server** (**+**) no grupo **User**.
3. Escolha **HTTP (HTTP or Server-Sent Events)** e cole o endereço acima.
4. Informe o identificador `ultragestao` e escolha **Global** e depois **Copilot Global**.
5. Quando aparecer **Authenticate** nas ações do servidor, clique e entre com o seu login da gestão.

Ajuda oficial: [servidores MCP no VS Code](https://code.visualstudio.com/docs/copilot/customization/mcp-servers).

#### Outras ferramentas

Em princípio, qualquer ferramenta que aceite conector por endereço (servidor MCP remoto, com
login pelo navegador) funciona com o mesmo endereço, sem chave de API. Só as ferramentas acima
foram conferidas na ajuda oficial.

## O que dá para fazer

Peça em português, do seu jeito. Alguns exemplos:

| Assunto | Exemplo de pedido |
|---|---|
| Agenda do dia | "Como está a agenda de hoje? Separe por profissional." |
| Horários livres | "Quais horários a fonoaudióloga tem livres na semana que vem, à tarde?" |
| Pacientes | "Ache a paciente Helena Duarte e me dê um resumo." |
| Pendências de PIT | "Quais PITs ainda têm sessões por agendar?" |
| Autorizações | "Quais autorizações de convênio estão pendentes esta semana?" |
| Agendar | "Agende a Helena Duarte com a fono toda terça às 14h, por 8 semanas." |
| Remarcar e cancelar | "Remarque a sessão de quinta do Miguel para sexta às 10h." |
| Presença | "Marque presença do Miguel na sessão de hoje às 9h." |
| Implantação | "O que falta configurar para os horários aparecerem na agenda?" |
| Cadastro por planilha | "Importe os convênios e os planos desta planilha." |

A lista de PITs por agendar traz **todos** os que têm sessão faltando, não só os da semana. As
autorizações são consultadas por período, de até 31 dias.

**Cadastro por planilha** aceita: unidades, modalidades, procedimentos, salas, profissionais,
convênios, planos, preços, pacientes e escalas, nessa ordem. O que já existe na gestão não é
alterado. Se a sua IA não aceitar arquivo anexo, cole o conteúdo da planilha na conversa.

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
> - Pulada: 22/12, porque não há horário livre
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
> **IA:** Na Unidade Centro, 3 profissionais estão sem escala e 2 procedimentos estão sem preço
> no convênio. Sem escala, os horários não aparecem na agenda. Você tem as escalas numa planilha?
>
> **Você:** Tenho, segue a planilha.
>
> **IA:** Li a planilha. Proposta de importação, ainda **não gravada**: 3 escalas novas na
> Unidade Centro. Posso gravar?
>
> **Você:** Sim.
>
> **IA:** Pronto, as 3 escalas foram cadastradas e os horários foram gerados.

## Comandos do plugin (Claude Code)

| Comando | O que faz |
|---|---|
| `/ultragestao:agenda-do-dia [AAAA-MM-DD]` | Agenda de um dia, por profissional, com cancelados e faltas. Só consulta |
| `/ultragestao:pendencias [AAAA-MM-DD]` | Todos os PITs com sessões por agendar e as autorizações pendentes da semana. Só consulta |
| `/ultragestao:implantacao [pedido]` | Confere o que falta na configuração da clínica e cadastra por planilha |

Sem data, o primeiro usa o dia de hoje e o segundo, a semana atual (a semana vale para as
autorizações). Nas outras ferramentas não há comandos: é só pedir em português.

## Segurança e permissões

- **A IA faz só o que você já pode fazer na gestão.** Vale o seu perfil, na sua empresa e nas
  suas unidades. A tela de entrada mostra o que a IA poderá fazer: consultar, cadastrar e agendar.
- **Nada é gravado sem o seu "sim".** Para agendar, remarcar, cancelar, marcar presença ou
  importar, a IA mostra um resumo e espera a sua confirmação.
- **O que a IA não faz:** não exclui atendimentos, não altera cadastro que já existe e não
  reserva nem remarca sessões de PIT (isso continua na tela de pré-agendamento da gestão).
- **Dados de paciente são sigilosos.** A IA é orientada a mostrar só o que você pediu, e o CPF
  vem mascarado. O que for consultado passa a fazer parte da conversa na ferramenta de IA:
  use a conta da clínica, cada pessoa com o próprio login, e não compartilhe a conversa.

### Como desconectar

| Ferramenta | Como |
|---|---|
| Claude | **Customize > Connectors**, e **Remove** ao lado da UltraGestão |
| ChatGPT | **Settings > Plugins** |
| Claude Code | `/mcp`, escolha `ultragestao` e **Clear authentication**. Para remover o plugin: `claude plugin uninstall ultragestao@ultrahealthcare` |
| Codex | `codex mcp logout ultragestao` e `codex mcp remove ultragestao` |
| VS Code | Em **MCP Servers**, abra o menu **...** do servidor e escolha **Uninstall** |

Se alguém saiu da clínica, o administrador desativa o acesso da pessoa na gestão: a conexão da IA
para de funcionar junto.

## Problemas comuns

| O que aparece | O que fazer |
|---|---|
| "Não encontrado, ou você não tem acesso" | O registro não existe ou é de outra empresa ou unidade. Confira o nome e a unidade. Se deveria ter acesso, fale com o administrador da clínica |
| "Seu perfil nesta empresa não permite..." | A área não está liberada no seu perfil. Quem libera é o administrador da clínica. A mudança pode levar 1 minuto para valer |
| "Esta conexão só tem permissão de leitura" | A conexão é antiga. Saia e entre de novo na UltraGestão pela sua IA |
| A IA consulta, mas não oferece agendar | A ferramenta ou o seu plano pode estar limitado a consultas. Nesse caso, grave pela gestão |
| "Você não tem acesso ativo à gestão" | Fale com o administrador da clínica |
| Pede login de novo, ou parou de responder | A sessão venceu. Saia e entre de novo |
| A lista veio cortada | As listas vêm de 20 em 20 e os períodos têm no máximo 31 dias. Peça "mostre mais" ou um período menor |
| A IA não tem certeza se gravou | Peça para ela conferir a agenda antes de tentar de novo |

## UltraFetal (laudos)

Consulte os exames e laudos do UltraFetal conversando com a sua IA: listar os exames do dia,
conferir o que vai para a impressão de um laudo e entender como um campo está configurado na
clínica. **Só consulta:** a IA não altera exame, laudo nem formulário.

### Comece em 1 minuto

```text
Quero usar o UltraFetal (laudos da Ultra Health Care) aqui com você.

Se você é o Claude Code: rode no terminal, nesta ordem, `claude plugin marketplace add UltraHealthCare/conectores-ia` e `claude plugin install ultrafetal@ultrahealthcare`, e confira com `claude plugin list`. Depois me peça para fechar e abrir o Claude Code, digitar /mcp, escolher ultrafetal e entrar com a minha conta do UltraFetal.

Se você é outra IA: me guie, um passo de cada vez, para adicionar um conector pelo endereço https://mcp.ultrahealth.care/laudo (é um servidor MCP remoto; o login é feito por mim, sem chave de API).

Não peça a minha senha: eu mesmo entro, na página da Ultra Health Care que vai abrir no navegador.
```

Você entra com a sua conta do UltraFetal. A senha é digitada só na página da Ultra Health Care;
a IA não vê.

### Conectar

O passo a passo é o mesmo da [UltraGestão](#conectar-na-sua-ia), trocando o nome e o endereço:

| Onde | O que muda |
|---|---|
| Claude e ChatGPT | Nome `UltraFetal` e endereço `https://mcp.ultrahealth.care/laudo`. No ChatGPT, o plano Pro basta, porque o UltraFetal só consulta |
| Claude Code | `claude plugin marketplace add UltraHealthCare/conectores-ia` e `claude plugin install ultrafetal@ultrahealthcare`; depois `/mcp`, `ultrafetal` |
| Codex | `codex mcp add ultrafetal --url https://mcp.ultrahealth.care/laudo` e `codex mcp login ultrafetal` |
| VS Code | Endereço `https://mcp.ultrahealth.care/laudo` e identificador `ultrafetal` |

Se você já usa a UltraGestão no Claude Code, o marketplace já está adicionado: basta o
`claude plugin install ultrafetal@ultrahealthcare`.

### O que dá para fazer

| Assunto | Exemplo de pedido |
|---|---|
| Exames do dia | "Quais exames a minha clínica fez hoje?" |
| Achar um exame | "Ache os exames da paciente Helena Duarte deste mês." |
| Conferir um laudo | "No último exame da Helena, o que saiu na seção de biometria fetal?" |
| Valor estranho | "Por que o peso fetal do exame de hoje das 10h saiu tão baixo?" |
| Formulário | "Por que o campo de translucência nucal não aparece no laudo da minha clínica?" |

Os nomes dos exemplos são fictícios. Comandos do plugin no Claude Code:
`/ultrafetal:exames-do-dia [AAAA-MM-DD]`, `/ultrafetal:conferir-laudo [paciente ou exame]` e
`/ultrafetal:formulario [formulário ou campo]`.

### Segurança e acesso

- **Você só vê as clínicas liberadas para você no UltraFetal.** "Não encontrado" pode ser falta de
  acesso: a resposta é a mesma de propósito. O acesso é liberado no Perfil do UltraFetal ou pelo
  suporte, e pode levar 1 minuto para valer.
- **A IA não altera nada.** Quando algo precisa mudar, ela diz o quê e onde, e a mudança é feita
  no UltraFetal.
- **Dados de paciente são sigilosos.** O que for consultado passa a fazer parte da conversa na
  ferramenta de IA: use a conta da clínica, cada pessoa com o próprio login, e não compartilhe a
  conversa.
- **Para desconectar**, siga a tabela [Como desconectar](#como-desconectar) trocando
  `ultragestao` por `ultrafetal`.

## Suporte

Fale com o suporte da Ultra Health Care pelos canais de atendimento de sempre.
