# Arquitetura e requisitos atuais

Este documento descreve o código em uso. O escopo formal da RFC do portfólio deve ser alinhado com o orientador; este arquivo não comprova sua aprovação.

## Escopo funcional

| ID   | Funcionalidade                             | Implementação                                                                |
| ---- | ------------------------------------------ | ---------------------------------------------------------------------------- |
| RF01 | Cadastrar e listar imóveis por imobiliária | Página `/imoveis`, API de imóveis e repositório                              |
| RF02 | Editar imóvel, preço e status              | Formulário aberto pelo card e API de atualização; exclusão restrita por papel no serviço |
| RF03 | Consultar histórico de alterações          | Auditoria com responsável, data e valores anteriores/novos                   |
| RF04 | Buscar imóveis por descrição               | Interpretação via Google Gemini ou regras locais; filtros e ordenação no catálogo |
| RF05 | Publicar uma vitrine por imobiliária       | Rota pública `/vitrine/[slug]`, renderizada no servidor; conteúdo e imóveis exibidos editados pelo gestor em `/minha-vitrine` (seção `vitrine` de `/api/settings`) |
| RF06 | Receber um contato pela vitrine            | `POST /api/leads`, persistência do contato e sugestão de imóveis             |
| RF07 | Atualizar perfil e dados da imobiliária    | `/configuracoes` e `/api/settings`                                           |
| RF08 | Entrar e retornar a acessos recentes       | `/login` e `/api/auth`, com senha e sessões revogáveis no PostgreSQL          |
| RF09 | Agregar anúncios de outros sites           | Tela "Anúncios do mercado" (`/crawler`) e `/api/crawler`; descoberta assistida por IA, coleta determinística, exibição junto aos imóveis próprios (sem os valores de aluguel, abaixo de R$ 35 mil) opção de trazer o anúncio para a carteira e aviso quando o anúncio de origem sai do site |
| RF10 | Acompanhar contatos em um quadro por etapa | Página `/contatos` e `/api/leads`; mudança de etapa por arrasto, edição e exclusão do contato e sugestão de imóveis pela busca |

O RF09 indexa apenas dados factuais e o endereço do anúncio na origem: nada de conteúdo é copiado, e os anúncios externos ficam em tabelas separadas das do portfólio próprio. Detalhes em [Agregação de anúncios](Agregacao-de-anuncios).

Assinatura e cobrança não fazem parte do código ativo; as diferenças em relação à proposta original estão em [Escopo e mudanças em relação à RFC](Escopo-e-mudancas-em-relacao-a-RFC). O Supabase pode hospedar o PostgreSQL; seus serviços de autenticação e APIs automáticas não são usados.

## Componentes

Os diagramas de contexto, contêineres e componentes no modelo C4 estão em [Diagramas C4](Diagramas-C4). O diagrama abaixo é a visão resumida.

```mermaid
flowchart LR
    Usuario[Corretor ou gestor] --> Portal[Painel Next.js]
    Visitante[Visitante] --> Vitrine[Vitrine pública]
    Portal --> API[Route Handlers]
    Vitrine --> API
    Vitrine --> Servicos
    API --> Servicos[Serviços de domínio]
    Servicos --> Repositorios[Repositórios]
    Repositorios --> PostgreSQL[(PostgreSQL: DATABASE_URL)]
    Repositorios --> JSON[(JSON: somente modo local)]
    Servicos --> Gemini[Google Gemini: interpretação e descoberta de extração]
    Servicos --> Externos[Sites de terceiros: robots.txt e listagens]
```

O frontend e o backend pertencem à mesma aplicação Next.js. Serviços concentram as regras; repositórios concentram leitura e gravação. O estado de interface usa React e Zustand, enquanto consultas e mutações utilizam TanStack Query onde necessário.

## Modelo lógico

```mermaid
erDiagram
    TENANT ||--o{ USER : possui
    TENANT ||--o{ PROPERTY : possui
    USER ||--o{ PROPERTY : responsavel
    PROPERTY ||--o{ PROPERTY_AUDIT_LOG : registra
    USER ||--o{ PROPERTY_AUDIT_LOG : executa
    TENANT ||--o{ EXTERNAL_SOURCE : cadastra
    EXTERNAL_SOURCE ||--o{ EXTERNAL_LISTING : indexa
    TENANT ||--o{ LEAD : recebe
    USER ||--o{ LEAD : responsavel
```

Os tipos estão em `src/types/domain.ts`. A migration `001_initial.sql` define as tabelas, relações e índices do schema privado `imovelink`; a 002 acrescenta autenticação, e a 003 converte IDs e referências para UUID nativo, preservando os vínculos. Os repositórios PostgreSQL são assíncronos; operações de imóvel e auditoria compartilham uma transação. O JSON permanece apenas como modo local, sem as garantias relacionais do PostgreSQL. Uma conexão configurada que falha não provoca retorno silencioso ao arquivo.

## Fluxos principais

As histórias de usuário e o passo a passo de cada fluxo, com diagramas de sequência e cenários de erro, estão em [User stories e fluxos](User-stories-e-fluxos).

1. **Gestão de imóveis:** o corretor cadastra um imóvel; o serviço verifica a permissão, o repositório grava e uma entrada de auditoria é criada. Alterações de preço/status também registram estados anterior e novo. A página permite consultar esse histórico.
2. **Busca:** uma descrição é enviada à API; a entrada é validada, a intenção é interpretada e o catálogo da imobiliária é filtrado. Os resultados permitem consultar detalhes e copiar as informações. O modo de interpretação é informado na tela.
3. **Vitrine e contato:** o visitante descreve seu interesse e informa contato; a API registra o lead, extrai os critérios do pedido (com IA quando disponível, por regras locais caso contrário), aplica uma pontuação por regras e retorna imóveis do catálogo. O contato entra no quadro de contatos, na etapa Novo.
4. **Configurações:** o usuário consulta e atualiza seu perfil; gestores também atualizam dados da imobiliária. O estado da interface é sincronizado após a gravação.
5. **Quadro de contatos:** o corretor vê os contatos da imobiliária em colunas por etapa, move cada um conforme a negociação avança, corrige os dados do contato e pede à busca imóveis compatíveis com o que o contato escreveu. Só o gestor exclui contatos.
6. **Agregação:** o gestor informa a URL de uma listagem; o sistema confere o `robots.txt`, infere com IA como ler a página, comprova o resultado contra o próprio HTML e pede confirmação antes de salvar. As coletas seguintes reaplicam o mapa salvo sem usar IA. Veja [Agregação de anúncios](Agregacao-de-anuncios).

As entradas são validadas no servidor: imóveis, configurações, busca e o contato público da vitrine usam schemas Zod. Erros inesperados são respondidos com uma mensagem genérica, sem expor detalhes internos. Os cenários de erro de cada fluxo estão registrados em [User stories e fluxos](User-stories-e-fluxos).

## Busca e geografia

A busca tem extração de critérios, filtros obrigatórios e ordenação por relevância textual/proximidade. Sem chave ou durante falha do provedor, usa regras locais e informa essa condição. Detalhes em [BUSCA_INTELIGENTE.md](Busca-inteligente).

As coordenadas são aproximações de bairros; Haversine estima distância em linha reta. Não há geocodificação de endereços, embeddings, PostGIS ou pgvector em execução.

## Permissões e limitações de autenticação

`BROKER`, `AGENCY_ADMIN` e `SUPER_ADMIN` são os papéis do domínio. Os serviços verificam permissões para criação, edição, exclusão e configuração da imobiliária. O acesso a configurações também verifica a relação do usuário com a imobiliária.

As páginas internas validam a sessão no layout do servidor. As APIs privadas usam `requireSession`: usuário, imobiliária e papel são lidos no servidor, e identidades enviadas pelo cliente não concedem autoridade. Senhas usam scrypt e sessões usam tokens aleatórios cujo hash fica no PostgreSQL. Logout revoga os tokens deste navegador. Veja [AUTENTICACAO.md](Autenticacao-e-autorizacao) para limites, primeiro acesso e testes. O JSON não oferece autenticação alternativa.

## Persistência e dados legados

O banco local existente é preservado. A importação inicial copia seus registros para tabelas vazias em uma única transação. Campos antigos de planos ou assinaturas não são importados. Consulte [POSTGRESQL.md](PostgreSQL).

O PostgreSQL remoto e as migrations de domínio e autenticação foram aplicados. O workflow do GitHub Actions executa typecheck, lint, testes com portão de cobertura, análise do SonarCloud e build; as métricas são expostas ao Prometheus (veja [Monitoramento](Monitoramento)). Todo push na `main` aprovado nesses portões é publicado no Azure App Service pelo mesmo workflow (veja [Deploy](Deploy)).
