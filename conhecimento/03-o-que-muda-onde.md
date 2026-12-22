# 03 — O que muda onde

Este é o arquivo central para responder pedidos. Ele traduz **"quero que o bot faça X"** em **"vá em tal tela → tal campo"**.

Todos os ajustes abaixo são feitos no **Editor do cliente** (https://tcs-ten-topaz.vercel.app). Lembre sempre de **clicar em Salvar** ao final.

---

## Configurável x Estrutural — a primeira pergunta

Antes de responder qualquer pedido, decida em qual grupo ele cai:

| | **Configurável** | **Estrutural** |
|---|---|---|
| O que é | Muda o conteúdo de **um cliente** | Muda o **motor** do bot (vale pra todos) |
| Quem faz | A própria equipe, pelo painel | Um desenvolvedor |
| Exemplos | Tom de voz, FAQ, produtos, quando escalar | Formato das mensagens, regras anti-invenção, adicionar capacidade nova |

A maioria esmagadora dos pedidos é **configurável**. A lista de itens estruturais está no fim deste arquivo e detalhada no `04-referencia-tecnica`.

> **O cadastro do cliente é a verdade absoluta.** O bot considera verdade o que está no cadastro do cliente. Dado que muda a cada evento (ID e senha de reunião, link ou horário de uma aula) e dado desatualizado ou errado no cadastro são trabalho do operador: manter o cadastro em dia é do time, pelo painel. Nunca é estrutural nem caso para desenvolvedor. Se o bot fez o que o cadastro manda, o conserto é no cadastro.

---

## Tabela: jeito de falar e personalidade

| Quero que o bot... | Onde mudar |
|---|---|
| ...fale de um jeito mais **formal / acolhedor / divertido / direto** | Persona → **Tom de voz** (escolher a opção) |
| ...trate o cliente por **"senhor/senhora"** (ou voltar pra "você") | Persona → **Como tratar o lead** |
| ...seja mais **proativo**, ou só **responda quando perguntado** | Persona → **Postura do bot** |
| ...possa (ou não) usar **gírias** | Persona → **Bot pode usar gírias leves** |
| ...mude o **nome** | Persona → **Como o bot deve se chamar** |
| ...se **apresente de outro jeito** ou com outro cargo (ex: "consultora") | Persona → **Frase de apresentação do bot** (sem as palavras "virtual", "IA", "robô", "bot" ou "automatizado": ver nota abaixo) |
| ...**passe para a equipe** quando o aluno perguntar se está falando com IA, robô ou pessoa | Persona → **Quando o lead deve ser escalado pra humano** (adicionar uma frase com essa situação). Sem essa regra, o bot responde só "Eu sou [nome], do time [X]" e segue o assunto |
| ...**diga que é uma IA** ou **diga que é humano** | **Não dá.** Desde 12/11/2026 o bot nunca se declara virtual, IA, robô, humano ou não humano, em nenhum cliente (regra do motor). O que se ajusta é o nome e o time da apresentação e se a pergunta deve ir para a equipe (linha acima) |
| ...fale **diferente quando o cliente está chateado / empolgado / sumido** | Tom e Contexto → **Tom por momento do lead** (adicionar um item) |
| ...**pare de fazer** algo específico (ex: parar de mandar emoji demais) | Tom e Contexto → **Comportamentos adicionais a evitar** (adicionar uma frase) |
| ...aja diferente **fora do horário comercial** | Tom e Contexto → **Janela de atendimento** + **Tom a adotar fora do horário** |

> 🪪 **Como o bot fala de si (desde 12/11/2026).** Sobre quem é, o bot diz só o **nome e o time** que estão na Persona. Ele **nunca** diz que é assistente ou atendente virtual, IA, robô, bot, automatizado, humano ou não humano. Se uma resposta sair assim, ela **não é enviada** e a conversa vai para a equipe com uma nota. Por isso: na **Frase de apresentação do bot**, escreva nome e time (ex.: "do time de Customer Success da [empresa]"), sem "virtual" nem "IA". Se a frase estiver **vazia**, o painel usa um texto padrão que diz "atendente virtual", e, se o bot repetir esse texto, a resposta é barrada e a conversa vai para a equipe: **preencha sempre a frase**. Mencionar uma ferramenta do produto ("a IA do curso") é permitido.

---

## Tabela: o que o bot sabe e responde

| Quero que o bot... | Onde mudar |
|---|---|
| ...saiba **responder uma pergunta nova** | Base de Conhecimento → **Perguntas frequentes** (adicionar item: pergunta + resposta) |
| ...**corrija uma resposta errada** | Base de Conhecimento → editar a **Resposta** do item de FAQ correspondente |
| ...saiba sobre um **produto / serviço / preço** | Catálogo → **Produtos** (adicionar ou editar o produto) |
| ...fale de uma **promoção** | Catálogo → **Promoções** |
| ...**pare de oferecer** um produto (esgotou / pausou) | Catálogo → o produto → campo **Status** ("esgotado", "pausado" ou "lista de espera") |
| ...explique um **passo a passo** (agendar, cancelar, trocar senha) | Procedimentos → **Procedimentos operacionais** |
| ...mande um **link** (área de membros, comunidade) | Procedimentos → **Links úteis** |
| ...passe um **telefone ou contato** de suporte | Procedimentos → **Contatos de suporte humano** |
| ...conte a **história da empresa** ou sobre o **fundador** | Contexto do Negócio → **História** / **Fundador** |
| ...cite **diferenciais** ou **números** da empresa | Contexto do Negócio → **Diferenciais** / **Números oficiais** |
| ...informe as **redes sociais** | Contexto do Negócio → **Redes sociais oficiais** |

> ⚠️ Se o bot está "inventando" ou errando uma resposta: na maioria das vezes a informação certa **não está cadastrada**. Cadastre-a na Base de Conhecimento (ou Catálogo) — não é um defeito do bot.

> 💡 **O bot já sabe o nome do cliente** (e também e-mail e telefone) automaticamente — esses dados vêm do contato no WhatsApp/Chatwoot, então **não há campo no painel pra preencher isso** e o bot consegue chamar a pessoa pelo nome sozinho. Por privacidade, ele não fica repetindo e-mail/telefone do cliente sem ser pedido. Se o **nome** estiver aparecendo errado, corrija o **contato dentro do Chatwoot** (não é ajuste do painel do bot).

---

## Tabela: quando passar pra um humano

| Quero que o bot... | Onde mudar |
|---|---|
| ...**escale pra um humano** quando o cliente disser/fizer algo (regra geral) | Persona → **Quando o lead deve ser escalado pra humano** |
| ...escale por um motivo **operacional** específico (ex: falha num processo) | Procedimentos → **Quando o bot deve direcionar pra humano** |
| ...escale em uma **fase específica** do funil | Estratégia de Atendimento → a fase → **Sinais de escalação** |
| ...tenha **atenção redobrada** com um sinal de risco | Tom e Contexto → **Sinais de alerta** |

---

## Tabela: estratégia de venda / funil

| Quero que o bot... | Onde mudar |
|---|---|
| ...**ofereça ou não** algo dependendo do momento do cliente | Estratégia de Atendimento → **Fases do funil** (campos "O que oferecer" / "O que NÃO oferecer" da fase) |
| ...tenha um **objetivo diferente** em cada fase do cliente | Estratégia de Atendimento → a fase → **Objetivo do turno** |
| ...siga uma **regra de venda que vale sempre** | Estratégia de Atendimento → **Regras gerais de atendimento** |

---

## Tabela: ligar e desligar

| Quero... | Onde |
|---|---|
| ...**ativar** um cliente (ligar o bot) | Editor do cliente → botão **"Ativar cliente"** (precisa das 3 seções obrigatórias + 1 inbox) |
| ...**desligar o bot** de um cliente | Editor do cliente → botão **"Desativar"** |
| ...criar um **cliente novo** | Lista de clientes → **"+ Novo cliente"** |

---

## O que é ESTRUTURAL (precisa de desenvolvedor)

Se o pedido cair em algum destes casos, **não dá pra fazer pelo painel**. Avise que precisa de um dev e use o `04-referencia-tecnica` para montar o resumo do chamado.

| Pedido | Por que é estrutural |
|---|---|
| Mudar o **tamanho ou formato** das mensagens (os "balões" do WhatsApp) | Faz parte do motor do bot, igual pra todos os clientes. |
| Mudar como o bot **lê áudios ou imagens** | É uma etapa técnica do fluxo. |
| Mudar a **mecânica** de como o bot escala (não os gatilhos, mas o "como") | Lógica central do sistema. |
| Mudar as **regras de não inventar resposta** | Regra de segurança central. |
| **Adicionar uma capacidade nova** ao bot (ex: uma 8ª seção) | Exige criar peças novas no sistema. |
| Mudar a **estrutura do texto** de uma seção para **todos os clientes** | Mexe no "modelo" (template) compartilhado. |
| Mudar o comportamento do **"Supervisor"** (a checagem de qualidade do bot) | Componente central, igual pra todos. |
| Fazer o bot **não repetir** a mesma despedida/mensagem (ex: cliente agradece duas vezes) | Já é **estrutural e automático** desde 06/2026 — ver nota abaixo. |
| Fazer o bot **parar de repetir o nome do aluno** ou o **"é só me chamar" / "fico à disposição"** em toda resposta | Já é **estrutural e automático** desde 13/11/2026 — ver nota abaixo. Não precisa cadastrar nada. |
| O bot está **com erro, fora do ar ou não responde** | É um problema técnico, não de configuração. |
| A conversa chegou com a nota **`[ERRO NA AUTOMAÇÃO]`** (inclui o erro "Max iterations (10)") | O motor falhou duas vezes e abriu a conversa para a equipe (o "Max iterations" é o modelo tentando usar uma ferramenta que não existe, caso tratado em 24/11/2026). Não é cadastro e vale para todos os clientes: é caso para o time técnico. Atenda a conversa. |
| O bot **não respondeu** um "obrigado", um "já consegui" ou uma resposta automática | É proposital (desde 11/11/2026): quando todas as mensagens do aluno naquele momento são só agradecimento, despedida, confirmação de que deu certo ou resposta automática, o bot fica em silêncio, sem nota. Se havia pergunta, pedido ou problema e o bot não respondeu nem passou para a equipe, é caso para o time técnico. **Desde 22/12/2026 o cadastro manda primeiro:** se o cadastro do cliente diz como responder a esse tipo de mensagem (retribuir, oferecer algo, orientar o próximo passo, um texto fixo para a mensagem automática), o bot responde como ele manda e não fica em silêncio; fica em silêncio só quando o cadastro não diz nada para o caso ou manda não responder. Então, se o bot ficou em silêncio e o cadastro **já diz** o que responder, é caso para o time técnico; se o cadastro não diz, quem decide a conduta é o time, escrevendo-a no cadastro do cliente. Se a conversa tem risco, sofrimento, cobrança ou assunto pendente com a equipe, o bot segue as regras de passar para a equipe. |
| O bot disse **"amanhã" ou "hoje"** para um evento no dia errado | Desde 12/11/2026 o bot recebe a data de hoje e só usa "hoje/amanhã" quando a data do evento está cadastrada e bate. Confira se a **data** do evento (aula, live, prazo) está escrita no cadastro; se está e o erro continua, é caso para o time técnico. Se a data no cadastro está velha ou errada, o conserto é no cadastro. |
| O bot passou **ID, senha, link ou horário** de uma aula ou reunião velho ou errado | **Não é estrutural.** O cadastro do cliente é a verdade absoluta, e o bot repete o que está lá. Dado que muda a cada evento e dado desatualizado ou errado no cadastro são trabalho do operador: atualize no painel, na seção onde o dado está cadastrado (por exemplo Procedimentos → **Links úteis**), antes de cada evento. |
| O bot respondeu em **outro idioma**, narrou o próprio raciocínio ou se declarou **IA/humano** | Não deveria chegar ao aluno: o motor barra e manda para a equipe (desde 10, 11 e 12/11/2026). Se chegou, é caso para o time técnico. |
| O bot **passou para humano** uma pergunta que parecia simples | Se a informação não está cadastrada, passar para humano é a regra (não é defeito): cadastre a informação (Base de Conhecimento, Catálogo ou Procedimentos). Se a informação **está** cadastrada e mesmo assim foi para humano, é um caso para o time técnico (o Supervisor é igual para todos). Desde 12/12/2026 a 2ª linha da nota `[HANDOFF]` diz o motivo (`Tipo: …`): com `Tipo: sem resposta no cadastro` o bot não achou a resposta — confira se ela está cadastrada; se está, é caso para o time técnico. |

> Mesmo nesses casos, o assistente deve explicar **o que** precisa ser feito em linguagem simples e dar um resumo pro chamado — sem mandar a pessoa embora "no vácuo".

> ✅ **Anti-repetição já é nativo do motor (desde 06/2026).** O bot agora tem, no próprio motor, uma regra que o impede de repetir uma mensagem que ele já enviou na conversa — e um cuidado especial pra quando o cliente **agradece ou se despede uma segunda vez** (aí ele responde algo curtinho e diferente, em vez de repetir a despedida inteira). **A equipe não precisa cadastrar nada por cliente pra isso** — vale automaticamente pra todos. Se alguém pedir "faz o bot não repetir a despedida", a resposta é: *"Isso já está resolvido no próprio bot, não precisa configurar nada."*

> ✅ **Nome e fecho repetidos também já são tratados pelo motor (desde 13/11/2026).** Se o bot já chamou o aluno pelo primeiro nome nas últimas 12 horas, as respostas seguintes saem sem o nome quando ele é só um chamamento ("Maria, o link…" vira "O link…"). E a frase final de disponibilidade ("é só me chamar", "estou por aqui", "fico à disposição") sai quando já foi dita nas últimas 12 horas ou quando o aluno só confirmou ("ok", "entendi", "obrigado"); se não sobrar nada além de "Combinado!", o bot fica em silêncio. Fecho com condição concreta ("quando passar dos 7 dias, é só me chamar") continua. **Não cadastre regra por cliente para isso.** Ressalvas: o bot conhece só o primeiro nome do contato no WhatsApp/Chatwoot (apelido não entra), e a medida em produção ainda está pendente. Se ainda aparecer repetição, é caso para o time técnico.

---

## Notas privadas automáticas do bot (desde 04/11/2026; travas novas em 10, 11 e 12/11/2026)

Quando o bot não manda a resposta e abre a conversa para a equipe, ele deixa uma **nota privada** com o motivo. Notas que a equipe pode ver, e o que significam:

| Nota | O que significa | O que fazer |
|---|---|---|
| "O bot prometeu encaminhar o caso sem acionar a equipe. Texto não enviado: ..." | A resposta prometia registrar, anotar, repassar, avisar ou levar algo para a equipe, o professor, a coordenação ou outro setor (ou dizia que "a equipe vai verificar"), mas o bot não tinha acionado a equipe. Desde 13/11/2026 a regra pega também frases mais longas e no passado ("já registrei com a equipe…"). A resposta **não foi enviada** ao aluno e a conversa foi aberta para vocês. | Atender a conversa e, se for o caso, fazer de fato o que o bot ia prometer (ex.: repassar o problema ao professor). Algumas são só um recado de baixa urgência (ex.: um elogio ou feedback). |
| "Link fora do cadastro: ..." | A resposta trazia um link que não está no cadastro do cliente nem foi dito na conversa. Não foi enviada. | Se o link é válido, cadastre-o em **Procedimentos → Links úteis**. |
| "A resposta do bot veio vazia / longa demais / trouxe texto interno / trouxe marcador sem preencher" | A resposta não estava em condições de ir ao aluno. | Atender a conversa; se se repetir num cliente, avisar o time técnico. |
| "[ERRO NA AUTOMAÇÃO]" | O fluxo do bot falhou duas vezes seguidas e a conversa foi aberta para a equipe; nada foi enviado ao aluno. Inclui o erro "Max iterations (10)". | Atender a conversa e avisar o time técnico (estrutural, não é cadastro). |
| "O Supervisor devolveu decisão inválida..." | O motor não entendeu a decisão da checagem de qualidade. | Atender a conversa; avisar o time técnico se for frequente. |
| "A resposta do bot veio em outro idioma" | A resposta saiu em inglês ou espanhol. Não foi enviada. | Atender a conversa; avisar o time técnico se se repetir. |
| Nota de que o bot se declarou IA, virtual, robô ou humano, ou de que não escalou a pergunta "é IA?" que o cadastro manda escalar (desde 12/11/2026) | A resposta não foi enviada. | Atender a conversa. Se o aluno perguntou se fala com IA ou pessoa, siga a orientação do cliente para essa pergunta. |

**Reembolso e cancelamento:** se o cadastro do cliente (Persona ou Procedimentos) manda **perguntar o motivo antes de encaminhar**, o bot pode responder só acolhendo e perguntando o motivo, sem chamar a equipe na primeira vez. Isso só vale quando o cadastro manda; é uma regra de leitura do cadastro, igual para todos os clientes. **Se o aluno não responder o motivo, ninguém é chamado** (isso ainda não foi medido). Para mudar esse comportamento num cliente, ajuste o que está escrito nessa regra no cadastro dele.

---

## Cuidado ao escrever exemplos: não cole frases prontas em "tom" e estratégia

Vale para os campos **Tom por momento do lead** (Tom e Contexto) e para textos de tom/estratégia em geral:

- **Descreva a intenção, não a frase exata.** Ex. certo: *"acolher, tranquilizar e retomar o assunto pendente"*. Ex. errado: *"Oi! Que bom te ver de novo por aqui 😊"*.
- **Por quê:** o bot tende a **recitar literalmente** uma frase pronta que encontra cadastrada — e aí repete a mesma frase, igualzinha, em conversas diferentes. Isso soa robótico. Cadastrar a *orientação* (e não o roteiro) deixa o bot montar a frase do jeito dele, natural, a cada vez.
- **Exceção — FAQ:** na **Base de Conhecimento**, a **Resposta** de cada pergunta é factual e **deve** ser literal e precisa (preço, horário, política). Ali a precisão vem antes da naturalidade. A diferença: FAQ = o fato exato; tom/estratégia = como agir, nunca o texto pronto.
