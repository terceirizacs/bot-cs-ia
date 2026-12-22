# 04 — Referência técnica

Este arquivo é para o assistente usar em dois momentos:
1. Quando o pedido for **estrutural** — para montar um resumo útil pro chamado ao desenvolvedor.
2. Quando precisar **consultar o banco** (conector Supabase) — para saber onde a informação fica.

A equipe de CS não precisa entender este arquivo. Ele serve para o assistente dar respostas precisas.

---

## Como o sistema é construído (visão técnica)

O CS-IA tem três peças:

1. **Chatwoot** — recebe as mensagens do WhatsApp.
2. **n8n** — o "motor": um workflow único que processa cada mensagem, monta as instruções e gera a resposta. **Um workflow atende todos os clientes.**
3. **Supabase** — o banco de dados onde fica a configuração de cada cliente.

Quando chega uma mensagem, o n8n descobre de qual cliente ela é (pelo número da inbox do Chatwoot), busca a configuração desse cliente no Supabase e responde.

## Motor em produção (estado em 22/12/2026; o texto abaixo é de 12/12/2026 e foi acrescentado, não reescrito)

Dois "agentes" trabalham em cada resposta: o **Agent** escreve a resposta (lendo os trechos do cadastro e consultando as ferramentas internas) e o **Supervisor** confere se a resposta pode ir ao cliente ou se a conversa deve passar para uma pessoa. Se não há informação cadastrada, a regra do dono é **abrir handoff** (passar para humano), e o Supervisor é quem garante isso.

- **Versão em produção (desde 12/12/2026): o bot lê o cadastro direto.** Antes de escrever, o motor procura no cadastro do cliente (Base de Conhecimento, Catálogo, Procedimentos e Contexto do Negócio) os trechos mais parecidos com a mensagem do aluno, por palavras e sem IA no meio, e entrega esses trechos **copiados do cadastro** ao Agent e ao Supervisor. O bot responde com o que o trecho diz e não completa o que o trecho não diz. Se os trechos não cobrem a pergunta, ele procura de novo com outras palavras (ferramenta `buscar_cadastro`, também sem IA) antes de passar para a equipe. Saíram as 3 ferramentas de IA que liam a Base de Conhecimento, o Catálogo e os Procedimentos: com cadastros grandes elas não achavam o que estava lá (o que estava no fim do FAQ era achado em 15% das vezes). Ficam como ferramentas de IA o Tom e Contexto, a Estratégia de Atendimento e o Contexto do Negócio. **Nada muda na forma de cadastrar.** Limite conhecido: a busca é por palavras, então sinônimo ou erro de digitação do aluno às vezes não acha o trecho certo (a melhoria está planejada). Também desde 12/12, a nota `[HANDOFF]` tem na **2ª linha** o motivo da passagem: `Tipo: regra do cliente | Regra: "…"`, `Tipo: sem resposta no cadastro`, `Tipo: supervisor barrou | Motivo: …`, `Tipo: trava do bot | Motivo: …`, `Tipo: risco | Motivo: …` ou `Tipo: outro | Motivo: …`; anexo que a IA não lê vem como `[HANDOFF DIRETO]` com `Tipo: mídia`. Esse rótulo é escrito depois da decisão e não muda a decisão. "Sem resposta no cadastro" quer dizer que o bot não achou; vale conferir se a resposta está cadastrada. Ainda sem prova em volume real.
- **Antes, desde 24/11/2026:** a que traz a regra "escalar não é ferramenta" no texto-base do bot (`02-montar-prompt.js`). Antes, desde 19/11/2026, valia a versão com a nova tentativa automática e o fluxo de erro depois da espera; essa lógica continua valendo.
- **Modelos (desde 11/11/2026):** Agent, Supervisor e as ferramentas de IA (6 até 12/12/2026; desde então 3, mais a busca sem IA e o Haiku que escreve o motivo da nota) em `claude-haiku-5-5` (Anthropic). Reservas: `gemini-3.8-flash` no Agent e no Supervisor, OpenAI nas ferramentas. A conferência do formato da decisão do Agent usa `gemini-3.5-flash-lite`. Áudio: `gemini-3.5-flash-lite`, com Whisper da OpenAI como reserva (também quando o Gemini devolve a transcrição vazia). Antes de 11/11 as ferramentas usavam `gemini-3.5-flash-lite`; antes de 07/11 o Agent e o Supervisor usavam `gemini-3.8-flash`. Custo é estimativa.
- **Três decisões possíveis (desde 11/11/2026):** a cada mensagem o Agent escolhe **responder**, **escalar** (passar para a equipe, com o motivo) ou **ficar em silêncio**. O raciocínio dele fica separado e nunca vai ao aluno.
- **Escalar não é uma ferramenta (desde 24/11/2026):** o texto-base do bot diz, em duas linhas, que **não existe tool de escalar, transferir ou chamar humano**. O bot escala **fechando a resposta final** com a decisão `escalar` (campo `acao`) e o motivo; a equipe é avisada automaticamente. As **únicas ferramentas que existem** são as 6 de conteúdo (as seções ativas do cadastro) e a que fecha a resposta final (`format_final_json_response`). `responder`, `escalar` e `silencio` são valores da decisão, não ferramentas. Isso é estrutural e igual para todos os clientes: não se cadastra nada para isso. Ainda sem prova em volume real; confirme com o time técnico antes de afirmar que o problema acabou.
- **Erro "Max iterations (10)" e nota `[ERRO NA AUTOMAÇÃO]` (explicação de 24/11/2026):** acontece quando o modelo tenta usar uma ferramenta que não existe (foi assim em 23/11/2026, numa conversa em que o aluno pedia uma condição comercial que o cadastro manda escalar: o modelo tentou uma ferramenta de escalar). O n8n ignora em silêncio e chama o modelo de novo, até bater 10. A conversa não é perdida: o fluxo tenta de novo uma vez e, se falhar de novo, deixa a nota privada `[ERRO NA AUTOMAÇÃO]` e **abre a conversa** para a equipe. O que o time vê: essa nota e a conversa aberta; o aluno não recebe nada do bot. **É assunto do time técnico (estrutural, vale para todos os clientes), não de cadastro.** Se a nota cair fora do horário do time, ela espera até alguém abrir a conversa.
- **Silêncio (desde 11/11/2026):** o bot não responde quando todas as mensagens do aluno naquele momento são só agradecimento, despedida curta, confirmação de que deu certo ("já consegui", "deu tudo certo") ou resposta automática de outro negócio. Basta uma mensagem com pergunta, pedido ou problema para ele responder ou escalar. O silêncio não deixa nota nem etiqueta. Silêncio diante de resposta automática real ainda não foi visto em produção. **Atualizado em 22/12/2026 (ver o item seguinte):** o silêncio agora só vale quando o cadastro não diz como responder ao caso ou manda não responder; a trava que permite o silêncio reconhece mais tipos de mensagem automática.
- **Conduta do cadastro para agradecimento, aviso e mensagem automática (desde 22/12/2026):** no texto-base do bot (`02-montar-prompt.js`) entraram 2 linhas. (1) Agradecimento, despedida, elogio ou aviso do aluno ("concluí a etapa", "já fiz o passo"), sem pergunta: se o cadastro diz como responder, o Agent responde como ele manda, em vez de ficar em silêncio. (2) Mensagem automática do contato (resposta automática do WhatsApp, boas-vindas, menu, ausência, horário, aviso do sistema), sem nada escrito pela pessoa: o Agent segue a conduta que o cadastro define para esse caso antes de qualquer outra regra (texto fixo = envia exatamente esse texto; mandar não responder = silêncio; lembrete ou outro passo = faz esse passo) e não escala só por causa da mensagem automática. As duas linhas trazem uma proteção: com risco, sofrimento, cobrança ou assunto pendente com a equipe, valem as regras de escalar. No Supervisor, os itens 5d e 5e ganharam uma frase cada: o texto curto que o cadastro manda enviar para mensagem automática passa, e `[SEM_RESPOSTA]` exato não é resposta vazia quando a última mensagem é só mensagem automática de outro negócio ou aviso do sistema. No `03-consolidar-dados.js`, a trava do silêncio reconhece mais tipos de mensagem automática; ela só **permite** o silêncio, quem decide pelo cadastro é o Agent e o Supervisor confere. Estrutural e igual para todos os clientes. Testado só fora da produção (mensagem automática: certo em 19 de 41 casos de teste contra 3 antes); em produção, a primeira janela de 30 minutos não teve mensagem automática de outro negócio, então a parte nova ainda não foi vista com conversa real.
- **Idioma e texto interno (desde 10 e 11/11/2026):** a resposta ao aluno é sempre em português; resposta em inglês ou espanhol, ou que narra o próprio raciocínio ("o lead agradece…", "pela regra…"), ou que cita as fontes internas (base de conhecimento, persona, ferramenta), não é enviada e vira handoff.
- **Identidade (desde 12/11/2026):** o bot **nunca** se declara assistente ou atendente virtual, IA, robô, bot, automatizado, humano ou não humano, em nenhum cliente. Sobre quem é, diz só o **nome e o time** que estão na apresentação da persona. Se o aluno pergunta se fala com IA, robô ou pessoa: quando o cadastro manda escalar essa pergunta, o bot escala; quando não manda, responde só "Eu sou [nome], do time [X]" e segue o assunto. Se mesmo assim uma resposta sair com o bot se declarando, ela não é enviada e vira handoff com nota. Mencionar uma ferramenta do produto ("a IA do curso") não conta. Em produção desde 12/11; a trava ainda não disparou de verdade.
- **Data de hoje (desde 12/11/2026):** o Agent e o Supervisor recebem a data e a hora de Brasília. O bot só diz "hoje", "amanhã", "ontem" ou o dia da semana de um evento (aula, live, prazo) se a data dele estiver no cadastro ou na conversa e bater com hoje; evento que já passou não é tratado como futuro. Se a resposta errar nisso, o Supervisor manda para a equipe. A referência é a última mensagem da conversa. Data, link, ID ou senha de evento velho ou errado no cadastro não é defeito do motor: o cadastro do cliente é a verdade absoluta, e mantê-lo em dia é trabalho do operador (não vira chamado para desenvolvedor).
- **Balões (desde 12/11/2026):** o bot não quebra mais a mensagem em dois balões depois de abreviações como "Prof.", "Profa.", "Sr.", "Sra.", "Srta." e "Sto." (já não quebrava depois de "Dr." e "Dra."). Testado só fora do WhatsApp; falta ver num envio real.
- **Nome do aluno e fecho repetidos (desde 13/11/2026):** é o último ajuste antes do envio e só mexe no texto que vai ao aluno, olhando as últimas 12 horas da conversa. (a) **Nome:** se o bot já chamou o aluno pelo primeiro nome nesse período, o nome sai das respostas seguintes quando é só um chamamento ("Maria, o link…" vira "O link…"; "Oi, Maria!" vira "Oi!"). O nome fica quando faz parte da frase ou quando é o nome de alguém da persona (aluno com o mesmo nome do professor, por exemplo). (b) **Fecho:** a última frase de disponibilidade ("é só me chamar", "estou por aqui", "fico à disposição", "conte comigo", "teve algum outro ponto…") sai quando o bot já mandou um fecho nesse período ou quando o aluno só confirmou ("ok", "entendi", "obrigado"). Fecho com condição concreta ("quando passar dos 7 dias, é só me chamar") fica inteiro. Se o aluno só confirmou e não sobra nada além de "Combinado!" ou "Por nada!", o bot fica em silêncio. Testado em 209 respostas reais sem texto quebrado; a medida em produção ainda está pendente. O nome usado é o primeiro nome do contato no WhatsApp/Chatwoot: apelido diferente não é reconhecido.
- **Saída padrão (desde 03/11/2026):** se o Supervisor devolver uma decisão que o motor não reconhece, o bot não fica mudo: vira nota privada e a conversa é aberta para a equipe.
- **Regras do envio (Code `03-consolidar-dados.js`):** só vira resposta ao cliente o que o Supervisor mandou como resposta, até 1.500 caracteres, sem marcadores internos; link só se estiver no cadastro do cliente ou tiver sido dito na conversa por um humano ou pelo próprio cliente; fora disso vira handoff com o motivo na nota privada.
- **Trava de promessa de encaminhar (desde 05/11/2026):** se a resposta promete encaminhar, repassar ou acionar a equipe (ex.: "vou encaminhar", "a equipe vai analisar") sem que o bot tenha feito o handoff, a resposta não é enviada: vira handoff com a nota "O bot prometeu encaminhar o caso sem acionar a equipe. Texto não enviado: ...". Promessas de baixa urgência (como repassar um feedback) entram na regra por decisão do dono. **Ampliada em 13/11/2026:** passou a pegar promessa no futuro, no presente ou no passado ("vou registrar", "já anotei", "repassei", "vou avisar", "vou levar", "vou sinalizar", "vou escalar"…) junto de quem vai agir (equipe, time, setor, suporte, professor, coordenação, responsável, financeiro, pedagógico, técnico, gestão), na mesma frase e até 120 caracteres; e também "a equipe vai verificar/entrar em contato…" e "para a equipe verificar…". Antes, a distância aceita era curta e frases mais longas escapavam. Medida em 30 dias: depois da trava de 05/11, só 2 promessas escaparam, e a ampliação pega as duas. Frases que só orientam o aluno ("você pode reportar ao suporte pelo botão Ajuda", "vou te passar o link do suporte") não contam. Efeito colateral aceito: "vou levar seu elogio para o time" também vira handoff. Dentro do fluxo, a trava ampliada ainda não precisou agir (provada em testes e no histórico).
- **Item 4c do Supervisor (desde 05/11/2026):** a checagem aceita também a resposta que só acolhe e pergunta o motivo do reembolso quando as fontes do cliente mandam perguntar o motivo antes de encaminhar. Antes, essa resposta era barrada em todo cliente com essa regra. Medido em testes, sem prova em produção.
- **Alerta "FALHA DE GATILHO" no Discord (desde 24/11/2026):** quando o gatilho de um workflow cai (por exemplo, a conexão com a fila), o fluxo de alerta do time técnico avisa com o nome do workflow e a causa. Quer dizer que o gatilho de um workflow caiu; o n8n tenta reativar sozinho (na primeira vez, em segundos). Não é assunto de cadastro.
- **Monitor de modelos (fluxo `Monitor Modelos CS-IA`):** a cada 5 minutos testa `claude-haiku-5-5` e `gemini-3.8-flash` (a reserva) e avisa o time técnico no Discord na segunda falha seguida. Não vigia as ferramentas, o Parser nem erros dentro do atendimento.
- **Aviso:** as mudanças acima são recentes (de 07 a 24/11/2026) e ainda não há medida de qualidade em volume com conversa real; confirme com o time técnico antes de afirmar que está estável. Prazo externo: em 01/12/2026 o `gemini-2.5-flash` passa a ser redirecionado pelo Google para `gemini-3.5-flash-lite`.

Os fluxos e os códigos de produção ficam na pasta interna do projeto (`workflow/bot-cs-ia/`), fora deste repositório público; peça ao time técnico.

## Como o briefing vira o comportamento do bot

```
Equipe edita uma seção no painel
   → painel salva em clientes.briefing (JSON)
   → painel "renderiza": aplica um modelo (template) e gera um texto
   → texto é salvo em prompts.conteudo
   → n8n lê prompts.conteudo em cada conversa e usa como instrução do bot
```

Pontos importantes:
- A **fonte editável** é `clientes.briefing`. É o que o painel edita.
- O **texto que o bot usa** é `prompts.conteudo` — gerado automaticamente a partir do briefing. **Nunca editar `prompts.conteudo` direto**: ele é sobrescrito no próximo "Salvar".
- O painel transforma o briefing em texto usando "modelos" (templates) guardados na tabela `prompt_templates`.

---

## Tabelas do banco (Supabase) — para consultas via conector

| Tabela | O que guarda | Colunas-chave |
|---|---|---|
| `clientes` | Um registro por cliente | `id` (UUID), `nome`, `ativo` (bool), `briefing` (JSON com as 7 seções) |
| `inboxes` | As caixas de WhatsApp de cada cliente | `cliente_id`, `inbox_id_chatwoot` (número único), `ativo` |
| `prompts` | O texto já renderizado, por seção, por cliente | `cliente_id`, `tipo` (persona, catalogo...), `conteudo`, `ativo` |
| `prompt_templates` | Os modelos que transformam briefing em texto | `secao`, `versao`, `template_texto`, `schema_form`, `ativo` |
| `tipos_prompt` | A lista das 7 seções válidas | `tipo`, `ordem`, `obrigatorio` |
| `usuarios_autorizados` | Quem pode entrar no painel | `email`, `role` |

**Para ver a configuração de um cliente:** consulte `clientes` — a coluna `briefing` (JSON) tem as 7 seções com todos os campos. Os nomes internos dos campos estão no arquivo `02-mapa-do-frontend`.

**Como o n8n acha o cliente certo:** a partir do `inbox_id_chatwoot` da mensagem, ele faz `inboxes → clientes → prompts`. Se o cliente está inativo (`clientes.ativo = false`) ou a inbox está inativa, o bot não responde.

> 🔒 Lembrete: o conector Supabase é **somente leitura**. Só fazer `SELECT`. Nunca `INSERT`/`UPDATE`/`DELETE`/migration. Toda mudança vai pelo painel.

---

## Lista de itens ESTRUTURAIS e o que o dev precisa mexer

Quando um pedido for estrutural, use esta tabela para dizer ao dev (no resumo do chamado) qual arquivo/parte está envolvido.

| Pedido típico | Onde o dev mexe |
|---|---|
| Formato/tamanho das mensagens (balões do WhatsApp), inclusive onde o balão quebra | Code node `04-particiona-mensagem.js` e/ou workflow n8n |
| Regra de como o bot fala de si (nunca se declarar virtual, IA, robô ou humano) e travas do envio (idioma, texto interno, autodeclaração, silêncio) | `02-montar-prompt.js` (regras do Agent e do Supervisor) e `03-consolidar-dados.js` (travas) — igual para todos os clientes |
| Data de hoje, "amanhã" e dia da semana de eventos | `02-montar-prompt.js` |
| Repetição do nome do aluno e do fecho "é só me chamar" | `03-consolidar-dados.js` (último ajuste antes do envio) |
| Regras-base do bot, preâmbulo, regras anti-invenção | `workflow/bot-cs-ia/code-nodes/02-montar-prompt.js` (o `preambuloBase`) |
| Comportamento do "Supervisor" (a checagem de qualidade) | `workflow/bot-cs-ia/code-nodes/02-montar-prompt.js` (`systemMessageSupervisor`) |
| Mecânica de como o bot escala / lê o histórico (inclui a regra "escalar não é ferramenta", de 24/11/2026) | `workflow/bot-cs-ia/code-nodes/02-montar-prompt.js` |
| Nota `[ERRO NA AUTOMAÇÃO]` ou erro "Max iterations (10)" (o bot falhou duas vezes e abriu a conversa) | Time técnico: `02-montar-prompt.js` (o texto-base) e o workflow n8n. Estrutural, não é cadastro |
| Regra de não-repetição / não repetir despedida | `workflow/bot-cs-ia/code-nodes/02-montar-prompt.js` (`preambuloBase` + heurística `segundaDespedida`). Já implementado em 06/2026 — normalmente não precisa de novo chamado. |
| Esqueleto/regras das ferramentas internas (desde 12/12/2026: 3 de IA + a busca `buscar_cadastro`, sem IA) | `workflow/bot-cs-ia/code-nodes/02-montar-prompt.js` e os nodes `Busca: pedacos`, `Busca: seleciona` e `buscar_cadastro` do workflow |
| Motivo escrito na 2ª linha da nota `[HANDOFF]` (`Tipo: …`) | Nodes `Rotulo: prepara`, `Classificar passagem` e `Rotulo da passagem` do workflow. Estrutural, não é cadastro |
| Adicionar uma capacidade/seção nova ao bot | `02-montar-prompt.js` + tabela `tipos_prompt` + novo node no n8n |
| Mudar a estrutura do texto de uma seção (vale pra todos os clientes) | `infra/prompt-templates/*.md` + re-render |
| Como o bot lê áudio ou imagem | Workflow n8n (bloco de áudio usa Gemini) |
| Debounce, consolidação de dados | Code nodes `01-combina-conteudo-msg.js`, `03-consolidar-dados.js` |
| Tratamento de erros / bot fora do ar | Workflow `Error CS AI` no n8n (falhas definitivas viram nota privada + conversa aberta); alerta de modelo fora do ar: fluxo `Monitor Modelos CS-IA` |
| Quem pode acessar o painel | Tabela `usuarios_autorizados` (gerenciada via SQL pelo time técnico) |

**Modelo de resumo pro chamado** (o assistente preenche e entrega pra equipe colar):

> **Tipo:** mudança estrutural (não dá pelo painel).
> **O que a equipe quer:** [descrição em linguagem simples]
> **O que provavelmente precisa ser mexido:** [arquivo/parte da tabela acima]
> **Cliente(s) afetado(s):** [um cliente / todos]

---

## Regras invioláveis do sistema (não sugerir contornar)

- Todo prompt mora em `workflow/bot-cs-ia/code-nodes/02-montar-prompt.js`. Editar prompt em outro lugar não tem efeito.
- O preâmbulo estrutural do bot é imutável; a persona do cliente **estende**, nunca substitui. (Em 24/11/2026 ganhou 2 linhas, só acrescentadas, com ok do dono: "escalar não é uma ferramenta". Nada foi removido nem afrouxado.)
- O Supervisor é igual pra todos os clientes — não se parametriza por cliente.
- As ferramentas têm regra anti-invenção: se não têm a informação, respondem que não sabem, e o bot escala. Isso é proposital. Desde 12/12/2026 a consulta à Base de Conhecimento, ao Catálogo, aos Procedimentos e ao Contexto do Negócio é feita sem IA: o bot recebe os trechos copiados do cadastro e não completa o que eles não dizem.
- O bot nunca se declara virtual, IA, robô, humano ou não humano (desde 12/11/2026). É estrutural e vale para todos os clientes; o que se configura por cliente é o nome e o time da apresentação (Persona) e se a pergunta "é IA?" deve ser escalada.
- O motor tem **regra anti-repetição** (desde 06/2026): o bot não repete uma mensagem que já enviou na conversa, e responde de forma curta/diferente quando o cliente agradece ou se despede de novo. É estrutural e vale pra todos — não se configura por cliente.
- O bot **enxerga o histórico completo da conversa, incluindo as próprias respostas** (rotuladas `bot:`). Isso é o que permite a regra anti-repetição funcionar. (Antes de 06/2026, o motor escondia as respostas do bot do próprio bot — isso mudou.)
- O bot **conhece os dados cadastrais do contato** (nome, e-mail e telefone) automaticamente, desde 07/2026. Esses dados vêm do próprio contato no Chatwoot/WhatsApp (`body.sender` no `02-montar-prompt.js`) — **não há campo no painel para isso**. Servem, na prática, para o bot **chamar o cliente pelo nome** (desde 13/11/2026, sem repetir o nome a cada resposta: ver "Nome do aluno e fecho repetidos" acima). Por privacidade, o bot **não repete o e-mail nem o telefone** de volta ao cliente sem ele pedir, e nunca os inventa. Se o **nome** aparecer errado, o ajuste é no **contato dentro do Chatwoot**, não no painel do bot.
