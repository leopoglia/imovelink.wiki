# User stories e fluxos de negócio

Esta página descreve quem usa o Imovelink, o que cada pessoa precisa conseguir fazer e como os fluxos de negócio atravessam o sistema, da tela ao banco. Os requisitos funcionais (RF01–RF09) estão em [Arquitetura e requisitos](Arquitetura-e-requisitos); cada história abaixo aponta o requisito que ela atende.

## Atores

| Ator | Quem é | Como acessa |
| --- | --- | --- |
| Corretor | Usuário com papel `BROKER` | Login com senha; vê, cadastra e edita imóveis e consulta o histórico |
| Gestor | Usuário com papel `AGENCY_ADMIN` | Tudo que o corretor faz, mais excluir imóveis, configurar a imobiliária e gerenciar fontes externas |
| Visitante | Pessoa interessada em um imóvel | Vitrine pública, sem login |

As permissões de cada papel estão em `src/lib/auth/rbac.ts`. Usuário, imobiliária e papel são sempre lidos da sessão no servidor (`requireSession`), nunca do que o navegador envia.

## User stories

Cada história tem critérios de aceite verificáveis na aplicação ou nos testes.

### Gestão de imóveis

**US01 — Cadastrar imóvel** (RF01)
Como corretor, quero cadastrar um imóvel com preço, endereço e características, para que ele entre no portfólio da minha imobiliária.

- O imóvel recebe um código sequencial da imobiliária e aparece na listagem.
- Título, valor de venda, bairro e descrição são obrigatórios; rua e número são opcionais. O formulário aponta o que falta antes de enviar; no servidor, dados inválidos são recusados com "Confira os dados do imóvel.", e a mensagem aparece no formulário.
- O valor de venda é digitado com máscara em reais (450.000). O bairro aceita qualquer nome, com sugestões dos bairros conhecidos e dos já usados na carteira.
- A foto é informada por link, com prévia; sem foto, o imóvel recebe uma imagem padrão do tipo.
- O botão Filtros abre um modal compacto com: busca por título, código, rua ou bairro; origem (carteira ou outros sites); tipo; status; bairro; mínimo de quartos; faixa de valor. Anúncios de outros sites não têm tipo nem status, então esses dois filtros mostram só a carteira. O botão do rodapé mostra quantos imóveis atendem aos filtros e fecha o modal; os filtros continuam valendo. O filtro roda no navegador sobre os dados carregados.
- O cadastro gera uma entrada de auditoria `CREATED` na mesma transação.

**US02 — Editar imóvel** (RF02)
Como corretor, quero alterar os dados, o preço ou o status de um imóvel, para manter o portfólio fiel à negociação.

- Clicar no card do imóvel abre o formulário de cadastro já preenchido; pelo teclado, o título do card abre o mesmo formulário. O status muda pelo seletor do próprio card.
- O formulário envia só os campos alterados; um campo desconhecido faz a requisição ser recusada.
- A alteração de preço registra `PRICE_UPDATED` e a de status registra `STATUS_CHANGED`, com os valores anterior e novo.
- Um imóvel de outra imobiliária responde como não encontrado.

**US03 — Excluir imóvel** (RF02)
Como gestor, quero excluir um imóvel, para retirar do portfólio o que não será mais ofertado.

- O corretor não tem a permissão `properties:delete` e recebe recusa.
- A exclusão fica registrada na auditoria, com quem excluiu e quando.

**US04 — Consultar histórico** (RF03)
Como corretor, quero ver o histórico de alterações de um imóvel, para saber quem mudou o quê e quando.

- Cada entrada mostra responsável, papel, data, ação e os estados anterior e novo.
- O histórico só traz registros da imobiliária da sessão.

### Busca

**US05 — Buscar por descrição** (RF04)
Como corretor, quero descrever em texto livre o que o cliente procura, para encontrar os imóveis compatíveis sem preencher filtros.

- A descrição precisa ter de 3 a 1.500 caracteres; fora disso a tela mostra "Descreva o imóvel em 3 a 1.500 caracteres."
- Os resultados vêm só do catálogo da imobiliária e dos anúncios externos indexados por ela.
- A tela informa se a interpretação foi feita pelo Google Gemini ou pelas regras locais.

**US06 — Continuar buscando sem a IA** (RF04)
Como corretor, quero que a busca funcione mesmo quando o serviço de IA está fora do ar, para não ficar sem atender o cliente.

- Sem chave configurada, ou com falha, prazo excedido ou resposta inválida do provedor, a busca usa as regras locais.
- A tela informa que o modo local está em uso e por quê.

### Vitrine e contato

**US07 — Ver a vitrine da imobiliária** (RF05)
Como visitante, quero ver os imóveis disponíveis de uma imobiliária em uma página pública, para conhecer as opções sem criar conta.

- A página `/vitrine/[slug]` é renderizada no servidor e não exige login, nem tem atalho para o painel.
- Mostra só imóveis disponíveis ou reservados que o gestor não escondeu, com foto, preço, quartos, banheiros, vagas e área.
- O visitante filtra por bairro e ordena por mais recentes, menor ou maior preço.
- A capa usa o título, o subtítulo, a foto e a cor definidos pela imobiliária; sem foto, usa a cor. O texto sobre a capa fica claro ou escuro conforme a cor escolhida.
- Um endereço de imobiliária inexistente não expõe dados de outra.

**US15 — Editar a vitrine** (RF05)
Como gestor, quero editar o que aparece na vitrine da minha imobiliária, para apresentá-la do meu jeito e escolher os imóveis divulgados.

- A tela `/minha-vitrine` (item "Vitrine" do menu) tem, ao lado do título, os botões "Copiar link", que copia o endereço público completo, e "Abrir vitrine", que abre a página em outra aba.
- O gestor edita título, subtítulo, texto "Sobre a imobiliária", foto de capa (por link), sigla e cor principal. Para ver o resultado, salva e abre a vitrine.
- A lista de imóveis disponíveis e reservados tem uma caixa por imóvel para mostrar ou esconder na vitrine. Vendidos e inativos não aparecem nem na lista.
- Esconder e mostrar de novo o mesmo imóvel não conta como alteração pendente.
- O corretor vê a tela, mas só quem tem `whitelabel:configure` salva; no servidor, outro papel recebe 403.
- O servidor recusa cor fora do formato `#RRGGBB`, link de capa que não comece com `http://` ou `https://` e sigla com mais de 3 letras. O conteúdo fica no `branding` da imobiliária, sem tabela nova.

**US08 — Deixar um contato** (RF06)
Como visitante, quero descrever o que procuro e deixar meu contato, para que um corretor me responda com opções.

- Nome, telefone e descrição são obrigatórios no formulário e validados de novo no servidor; e-mail é opcional.
- O botão "Tenho interesse" de um imóvel leva ao formulário já preenchido com o código e o título dele. A vitrine não manda o visitante para o WhatsApp: o pedido vira contato no quadro.
- Depois do envio, o visitante vê uma confirmação e os imóveis compatíveis; a pontuação do contato não aparece para ele.
- Um dado recusado pelo servidor aparece como mensagem no formulário, sem registrar o contato.
- O contato é gravado, vinculado a um corretor da imobiliária, e a página devolve até três imóveis compatíveis.
- Os critérios do pedido (tipo, bairro, orçamento, quartos) são extraídos pelo Google Gemini; sem a IA, por regras locais, e o contato é registrado do mesmo jeito.
- A pontuação soma regras sobre esses critérios (orçamento, bairro, compatibilidade com o estoque, urgência); não é um modelo treinado.
- Só o texto do pedido é enviado à IA; nome, e-mail e telefone não saem do sistema.

### Quadro de contatos

**US13 — Acompanhar os contatos por etapa** (RF10)
Como corretor, quero ver os contatos recebidos organizados por etapa da negociação, para saber quem atender primeiro.

- O quadro mostra uma coluna por etapa: Novo, Em contato, Visita agendada, Proposta, Fechado e Perdido.
- Cada cartão traz nome, pontuação, telefone, o que a pessoa procura e a data de recebimento.
- Só aparecem contatos da imobiliária do usuário logado.
- Arrastar o cartão para outra coluna grava a nova etapa; se o servidor recusar, o cartão volta para onde estava.
- Clicar no cartão (fora do telefone e dos botões) abre um diálogo de edição; pelo teclado, o nome do contato é o botão que abre esse diálogo. Nele dá para alterar nome, telefone, e-mail, o que a pessoa procura e a etapa. Quando o texto do pedido muda, a pontuação e o perfil são recalculados.
- No mesmo diálogo, o gestor pode excluir o contato, com confirmação em dois cliques. O corretor não vê essa opção. A exclusão é definitiva.

**US14 — Sugerir imóveis para um contato** (RF10)
Como corretor, quero ver imóveis compatíveis com o que o contato escreveu, para responder com opções concretas.

- O botão "Sugerir imóveis" usa a busca por descrição com o texto do próprio contato.
- São exibidos até três imóveis disponíveis, com código, título, bairro e preço.
- Sem imóvel compatível, o cartão informa isso em vez de ficar vazio.
- Contatos em Fechado ou Perdido não mostram o botão nem as sugestões.

### Conta e configurações

**US09 — Entrar no sistema** (RF08)
Como corretor, quero entrar com e-mail e senha, para acessar somente os dados da minha imobiliária.

- E-mail ou senha errados devolvem a mesma mensagem, sem revelar qual dos dois falhou.
- Tentativas repetidas são limitadas; a resposta traz `Retry-After` de 15 minutos.
- Sair revoga a sessão no servidor.

**US10 — Atualizar perfil e imobiliária** (RF07)
Como gestor, quero atualizar meus dados e os da imobiliária, para que a vitrine e o painel mostrem informações corretas.

- O corretor atualiza só o próprio perfil; os dados da imobiliária exigem a permissão `whitelabel:configure`.
- Um e-mail já usado por outra conta é recusado com "Este e-mail já está em uso."

### Agregação de anúncios

**US11 — Cadastrar uma fonte externa** (RF09)
Como gestor, quero informar o endereço da listagem de outro site, para que os anúncios dele apareçam junto aos meus imóveis.

- O sistema confere o `robots.txt` antes de ler a página e recusa quando a leitura é proibida.
- O mapa de extração proposto pela IA só é aceito se extrair anúncios do próprio HTML analisado.
- O gestor vê uma amostra do resultado e confirma antes de salvar.

**US12 — Coletar e consultar anúncios externos** (RF09)
Como corretor, quero ver os anúncios externos com selo de origem e link para o site original, para indicar ao cliente opções fora do meu portfólio.

- A coleta é disparada pelo gestor e reaplica o mapa salvo, sem usar IA; o corretor consulta o resultado.
- Só dados factuais são guardados (preço, bairro, quartos, área, endereço do anúncio); descrição e fotos ficam no site de origem.
- Sites que respondem 403 ou 429 têm a recusa respeitada e a tela explica o motivo.
- Anúncios abaixo de R$ 35 mil não são exibidos nem usados na busca: nos sites coletados, esses valores são de aluguel. Anúncios sem preço continuam visíveis.
- O botão "Trazer para a carteira" abre o cadastro de imóvel com título, valor, bairro, quartos, vagas e área do anúncio, o tipo deduzido pelo título, a foto (pelo endereço da imagem no site de origem, sem copiar o arquivo) e uma descrição escrita a partir desses dados. A descrição do anúncio original não é copiada. Salvo, o imóvel passa a ser da carteira, guarda o endereço do anúncio de origem e aparece na vitrine; o anúncio deixa de aparecer entre os externos.
- Quando uma coleta que leu a listagem inteira não encontra mais um anúncio, ele sai da lista de externos. Se esse anúncio deu origem a um imóvel da carteira ainda disponível ou reservado, o card mostra "Saiu do site de origem. Confira se foi vendido." com o link do anúncio; o status continua sendo decisão do corretor.
- Coleta interrompida (teto de páginas ou falha numa página) ou de fonte sem paginação não marca nenhum anúncio como saído.

## Fluxos de negócio completos

Os quatro fluxos abaixo vão da ação do usuário até a persistência e a resposta, com o cenário de erro de cada um.

### Fluxo 1 — Cadastro de imóvel com auditoria

Histórias: US01, US02, US04.

```mermaid
sequenceDiagram
    actor Corretor
    participant Tela as /imoveis
    participant API as POST /api/properties
    participant Servico as property.service
    participant Banco as PostgreSQL
    Corretor->>Tela: preenche e envia o formulário
    Tela->>API: dados do imóvel
    API->>API: requireSession (properties:create)
    API->>API: propertyInput.parse (Zod)
    API->>Servico: createProperty
    Servico->>Banco: transação: próximo código, imóvel, auditoria CREATED
    Banco-->>Servico: confirmado
    Servico-->>API: imóvel criado
    API-->>Tela: 201 com o imóvel
    Tela-->>Corretor: imóvel na listagem
```

| Etapa | O que acontece | Onde está |
| --- | --- | --- |
| Entrada | Formulário de imóvel (cadastro, edição e importação de anúncio externo), aberto pela página do portal | `components/property-form-dialog.tsx`, `src/app/(portal)/imoveis/page.tsx` |
| Autorização | Sessão validada; papel precisa de `properties:create` | `requireSession` em `auth.service.ts` |
| Validação | Schema Zod com limites de tamanho, valores e formato | `property-input.ts` |
| Regra | Código sequencial, coordenadas pelo bairro, imagem padrão | `property.service.ts` |
| Persistência | Imóvel e auditoria na mesma transação | `property.repository.ts` |
| Saída | 201 com o imóvel; a listagem é atualizada | `api/properties/route.ts` |
| Erro | Dados inválidos: 400 "Confira os dados do imóvel."; sem sessão: 401 e retorno ao login; sem permissão: recusa | `authErrorResponse` |

### Fluxo 2 — Busca por descrição

Histórias: US05, US06.

```mermaid
sequenceDiagram
    actor Corretor
    participant Tela as /busca-ia
    participant API as POST /api/search/ai
    participant Servico as ai-search.service
    participant Gemini as Google Gemini
    participant Banco as PostgreSQL
    Corretor->>Tela: descreve o imóvel
    Tela->>API: texto da busca
    API->>API: requireSession e validação Zod
    API->>Servico: searchWithAI
    alt chave configurada e provedor responde
        Servico->>Gemini: interpretar o texto
        Gemini-->>Servico: critérios em JSON validado
    else sem chave ou falha do provedor
        Servico->>Servico: extração por regras locais
    end
    Servico->>Banco: catálogo e anúncios externos da imobiliária
    Servico->>Servico: filtra e ordena
    Servico-->>API: resultados e modo de interpretação
    API-->>Tela: lista ordenada
```

| Etapa | O que acontece | Onde está |
| --- | --- | --- |
| Entrada | Texto livre de 3 a 1.500 caracteres | `src/app/(portal)/busca-ia/page.tsx` |
| Autorização | Sessão com `properties:view` | `api/search/ai/route.ts` |
| Interpretação | Gemini devolve critérios estruturados; a resposta é validada antes do uso | `property-query-ai.ts`, `gemini.mjs` |
| Regra | Filtros obrigatórios, depois ordenação por aderência textual e proximidade | `ai-search.service.ts`, `property-search.ts` |
| Persistência | Somente leitura | `property.repository.ts` |
| Saída | Resultados e o modo usado (`ai` ou `local`, com o motivo) | resposta da API |
| Erro | Texto fora do limite: 400; provedor indisponível: a busca continua pelas regras locais e avisa na tela | `ai-search.service.ts` |

Detalhes da interpretação e da pontuação em [Busca inteligente](Busca-inteligente).

### Fluxo 3 — Vitrine e captação de contato

Histórias: US07, US08.

```mermaid
sequenceDiagram
    actor Visitante
    participant Vitrine as /vitrine/[slug]
    participant API as POST /api/leads
    participant Servico as lead-qualification.service
    participant Banco as PostgreSQL
    Visitante->>Vitrine: abre a página da imobiliária
    Vitrine->>Banco: imóveis disponíveis (renderização no servidor)
    Visitante->>Vitrine: envia nome, telefone e o que procura
    Vitrine->>API: contato e descrição
    API->>Banco: confere a imobiliária e busca um corretor responsável
    API->>Servico: createAndQualifyLead
    Servico->>Servico: busca compatíveis e calcula a pontuação
    Servico->>Banco: grava o contato
    API-->>Vitrine: 201 com contato e imóveis sugeridos
    Vitrine-->>Visitante: sugestões na tela
```

| Etapa | O que acontece | Onde está |
| --- | --- | --- |
| Entrada | Formulário público com nome, telefone, e-mail opcional e descrição; "Tenho interesse" preenche a descrição com o imóvel escolhido | `vitrine-lead-capture.tsx`, `vitrine-imoveis.tsx` |
| Autorização | Rota pública; o contato só pode ser dirigido a uma imobiliária existente | `api/leads/route.ts` |
| Validação | Campos obrigatórios no formulário e, no servidor, schema Zod: imobiliária em UUID, nome de 2 a 120 caracteres, telefone com ao menos 8 dígitos, e-mail válido quando informado, descrição de 3 a 1.500 caracteres e canal de origem conhecido. A etapa e o corretor são definidos pelo servidor | `api/leads/route.ts` |
| Regra | Critérios extraídos pela IA (prazo de 8 s) ou por regras locais; pontuação por orçamento, bairro, compatibilidade e urgência | `lead-qualification.service.ts`, `ai-search.service.ts` |
| Persistência | Contato gravado e vinculado ao corretor | `lead.repository.ts` |
| Saída | 201 com o contato e até três imóveis compatíveis | resposta da API |
| Erro | Campo inválido, imobiliária inexistente ou sem responsável: 400 com a mensagem do campo, exibida no formulário. Falha interna: 500 com mensagem genérica, sem detalhes do banco | `api/leads/route.ts`, `vitrine-lead-capture.tsx` |

O contato gravado aparece no quadro de contatos, na etapa Novo; o acompanhamento está no Fluxo 5.

### Fluxo 4 — Agregação de anúncios de outro site

Histórias: US11, US12.

```mermaid
sequenceDiagram
    actor Gestor
    participant Tela as /crawler
    participant API as POST /api/crawler
    participant Servico as crawler.service
    participant Site as Site de origem
    participant Gemini as Google Gemini
    participant Banco as PostgreSQL
    Gestor->>Tela: informa a URL da listagem
    Tela->>API: ANALYZE
    API->>Servico: analisar (crawler:manage)
    Servico->>Site: robots.txt e página
    Servico->>Gemini: propor mapa de extração
    Servico->>Servico: aplica o mapa ao próprio HTML
    Servico-->>Tela: amostra dos anúncios
    Gestor->>Tela: confirma
    Tela->>API: SAVE
    API->>Banco: grava a fonte e o mapa
    Gestor->>Tela: coletar
    Tela->>API: COLLECT
    Servico->>Site: páginas da listagem
    Servico->>Banco: grava os anúncios, sem duplicar
```

| Etapa | O que acontece | Onde está |
| --- | --- | --- |
| Entrada | URL da listagem de outro site | `src/app/(portal)/crawler/page.tsx` |
| Autorização | Sessão com `crawler:manage` (gestor) | `crawler.service.ts` |
| Validação | Ações e campos por schema Zod; endereços internos e esquemas que não sejam http/https são recusados | `api/crawler/route.ts`, `crawler-fetch.ts` |
| Regra | `robots.txt` respeitado; mapa da IA comprovado contra o HTML; coleta determinística com paginação | `robots.ts`, `extraction-discovery.ts`, `listing-extraction.ts`, `pagination.ts` |
| Persistência | `external_sources` e `external_listings`, separadas do portfólio próprio | `external-source.repository.ts` |
| Saída | Anúncios com selo de origem e link para o site original na página de imóveis | `api/properties/route.ts` |
| Erro | Bloqueio por `robots.txt`, 403, 429, página sem anúncios no HTML ou tempo excedido: 400 com explicação em linguagem comum | tabela `EXPLICACAO` em `api/crawler/route.ts` |

Detalhes em [Agregação de anúncios](Agregacao-de-anuncios).

### Fluxo 5 — Acompanhamento de contatos no quadro

Histórias: US13, US14.

```mermaid
sequenceDiagram
    actor Corretor
    participant Quadro as Página /contatos
    participant API as /api/leads
    participant Servico as lead.service
    participant Banco as PostgreSQL
    participant Busca as /api/search/ai

    Corretor->>Quadro: abre o quadro
    Quadro->>API: GET /api/leads
    API->>Servico: listLeads (imobiliária da sessão)
    Servico->>Banco: contatos da imobiliária
    API-->>Quadro: contatos
    Corretor->>Quadro: move o cartão para outra etapa
    Quadro->>API: PATCH /api/leads/[id] com a etapa
    API->>Servico: updateLead
    Servico->>Banco: atualiza etapa (filtro por imobiliária)
    API-->>Quadro: contato atualizado
    Corretor->>Quadro: edita o contato no diálogo
    Quadro->>API: PATCH /api/leads/[id] só com os campos alterados
    API->>Servico: updateLead (recalcula a pontuação se o pedido mudou)
    Servico->>Banco: atualiza o contato (filtro por imobiliária)
    API-->>Quadro: contato atualizado
    Corretor->>Quadro: exclui o contato (só gestor)
    Quadro->>API: DELETE /api/leads/[id]
    API->>Servico: deleteLead
    Servico->>Banco: remove o contato (filtro por imobiliária)
    Corretor->>Quadro: pede imóveis sugeridos
    Quadro->>Busca: texto do contato
    Busca-->>Quadro: até três imóveis disponíveis
```

| Etapa | O que acontece | Onde |
| --- | --- | --- |
| Entrada | Quadro com uma coluna por etapa; mudança de etapa por arrasto ou pelo diálogo de edição, aberto com um clique no cartão, que também altera nome, telefone, e-mail e pedido | `(portal)/contatos/page.tsx` |
| Autorização | Sessão obrigatória; `leads:view` para listar, `leads:manage` para alterar e `leads:delete` (só gestor e administrador) para excluir; imobiliária e papel vêm da sessão | `api/leads/route.ts`, `api/leads/[id]/route.ts`, `rbac.ts` |
| Validação | Identificador em UUID; schema Zod com todos os campos opcionais e ao menos um presente: nome de 2 a 120 caracteres, telefone com ao menos 8 dígitos, e-mail válido ou vazio, pedido de 3 a 1.500 caracteres e etapa da lista de etapas | `api/leads/[id]/route.ts`, `lib/lead-stages.ts` |
| Regra | O serviço confere a permissão; qualquer transição de etapa é permitida; mudança no pedido recalcula pontuação e perfil; só campos de uma lista fixa podem ser gravados | `lead.service.ts`, `lead.repository.ts` |
| Persistência | Listagem, atualização e exclusão filtradas pela imobiliária na própria consulta | `lead.repository.ts` |
| Saída | O cartão muda de coluna na hora e é confirmado pela resposta do servidor; o diálogo envia só os campos alterados; "Sugerir imóveis" não aparece em Fechado e Perdido | página do quadro |
| Erro | Sem sessão: 401. Outra origem ou sem permissão: 403. Dados inválidos ou nada a alterar: 400. Contato inexistente ou de outra imobiliária: 404. Falha interna: 500 com mensagem genérica. Em recusa ao arrastar, o cartão volta à etapa anterior; no diálogo, a mensagem aparece e os dados digitados ficam | `api/leads/[id]/route.ts`, página do quadro |

Limitação conhecida: o arrasto usa a API nativa do navegador e não funciona em telas de toque; nesses aparelhos a etapa é alterada pelo diálogo de edição, que abre com um toque no cartão. A exclusão é definitiva e não fica no registro de auditoria.

## Rastreabilidade

| Requisito | Histórias | Fluxo | Testes principais |
| --- | --- | --- | --- |
| RF01 | US01 | 1 | `rbac-and-audit.test.ts`, `api-authorization.test.ts`, `property-filters.test.ts` |
| RF02 | US02, US03 | 1 | `rbac-and-audit.test.ts`, `property-audit.test.ts`, `property-form-dialog.test.ts`, `imoveis-page.test.ts` |
| RF03 | US04 | 1 | `property-audit.test.ts` |
| RF04 | US05, US06 | 2 | `ai-search.test.ts`, `ai-search-api.test.ts`, `gemini.test.ts` |
| RF05 | US07, US15 | 3 | `vitrine-page.test.ts`, `structured-data.test.ts`, `vitrine-lib.test.ts`, `vitrine-settings.test.ts`, `minha-vitrine-page.test.ts` |
| RF06 | US08 | 3 | `leads-api.test.ts`, `lead-qualification.test.ts`, `lead-qualification-ai.test.ts` |
| RF10 | US13, US14 | 5 | `lead-service.test.ts`, `leads-board-api.test.ts`, `leads-board-page.test.ts` |
| RF07 | US10 | — | `settings.test.ts`, `settings-page.test.ts` |
| RF08 | US09 | — | `authentication.test.ts`, `login.test.ts`, `password.test.ts` |
| RF09 | US11, US12 | 4 | `crawler-api.test.ts`, `listing-extraction.test.ts`, `robots.test.ts`, `external-search.test.ts`, `external-listings-sale.test.ts`, `pagination.test.ts`, `external-source-repository.test.ts`, `listing-left-origin.test.ts` |
