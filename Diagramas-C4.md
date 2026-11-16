# Diagramas C4

A arquitetura do Imovelink descrita pelo [modelo C4](https://c4model.com/), do mais amplo ao mais detalhado: contexto, contêineres e componentes. O quarto nível (código) não é desenhado; ele é o próprio repositório, e cada componente abaixo aponta o arquivo onde está.

Os diagramas usam Mermaid para ficarem versionados junto com a documentação. O modelo C4 não exige uma notação específica: cada caixa informa o tipo do elemento (pessoa, sistema, contêiner ou componente), a tecnologia e a responsabilidade.

Legenda: caixas azul-escuras são pessoas, azuis são partes do Imovelink e cinzas são sistemas externos.

## Nível 1 — Contexto

Quem usa o Imovelink e com quais sistemas externos ele conversa.

```mermaid
flowchart TB
    corretor["<b>Corretor</b><br/>[Pessoa]<br/>Cadastra imóveis e busca opções<br/>para os clientes"]
    gestor["<b>Gestor</b><br/>[Pessoa]<br/>Administra a imobiliária e as<br/>fontes externas de anúncios"]
    visitante["<b>Visitante</b><br/>[Pessoa]<br/>Vê a vitrine pública e deixa<br/>um contato"]

    imovelink["<b>Imovelink</b><br/>[Sistema de software]<br/>Gestão de imóveis, busca em linguagem<br/>natural, vitrine pública e agregação<br/>de anúncios de outros sites"]

    gemini["<b>Google Gemini</b><br/>[Sistema externo]<br/>Interpreta o texto da busca e propõe<br/>como ler a listagem de um site"]
    sites["<b>Sites de imobiliárias</b><br/>[Sistema externo]<br/>Publicam os anúncios que o<br/>Imovelink indexa e linka"]

    corretor -->|"Gerencia imóveis e busca<br/>[HTTPS]"| imovelink
    gestor -->|"Configura a imobiliária e<br/>cadastra fontes [HTTPS]"| imovelink
    visitante -->|"Consulta a vitrine e envia<br/>contato [HTTPS]"| imovelink
    imovelink -->|"Envia texto, recebe critérios<br/>estruturados [HTTPS/JSON]"| gemini
    imovelink -->|"Lê robots.txt e listagens<br/>[HTTPS/HTML]"| sites

    classDef pessoa fill:#08427b,stroke:#052e56,color:#ffffff
    classDef sistema fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef externo fill:#8a8a8a,stroke:#5f5f5f,color:#ffffff
    class corretor,gestor,visitante pessoa
    class imovelink sistema
    class gemini,sites externo
```

O Imovelink continua funcionando sem o Google Gemini: a busca passa a usar regras locais e avisa na tela. Dos sites de terceiros ele guarda apenas dados factuais e o endereço do anúncio, sempre respeitando o `robots.txt`.

## Nível 2 — Contêineres

As partes que executam ou guardam dados. Frontend e backend pertencem à mesma aplicação Next.js: são dois contêineres no sentido do C4 porque um roda no navegador e o outro no servidor, mas saem do mesmo repositório e do mesmo build.

```mermaid
flowchart TB
    usuario["<b>Corretor ou gestor</b><br/>[Pessoa]"]
    visitante["<b>Visitante</b><br/>[Pessoa]"]

    subgraph imovelink["Imovelink [Sistema de software]"]
        web["<b>Interface web</b><br/>[Contêiner: React 19, TanStack Query, Zustand]<br/>Telas do portal e formulário da vitrine,<br/>executadas no navegador"]
        app["<b>Aplicação servidor</b><br/>[Contêiner: Next.js 15 em Node.js 22]<br/>Renderiza as páginas, expõe as APIs,<br/>aplica regras de negócio e permissões"]
        banco[("<b>Banco de dados</b><br/>[Contêiner: PostgreSQL]<br/>Imobiliárias, usuários, sessões, imóveis,<br/>auditoria, contatos e anúncios externos")]
        prometheus["<b>Prometheus</b><br/>[Contêiner: Prometheus]<br/>Coleta métricas a cada 15 s e<br/>avalia as regras de alerta"]
    end

    gemini["<b>Google Gemini</b><br/>[Sistema externo]"]
    sites["<b>Sites de imobiliárias</b><br/>[Sistema externo]"]

    usuario -->|"Usa [HTTPS]"| web
    visitante -->|"Usa [HTTPS]"| web
    web -->|"Chama as APIs<br/>[JSON/HTTPS, cookie de sessão]"| app
    app -->|"Entrega páginas renderizadas<br/>[HTML]"| web
    app -->|"Lê e grava<br/>[SQL parametrizado, TLS]"| banco
    prometheus -->|"Coleta /api/metrics<br/>[HTTP]"| app
    app -->|"Interpretação e descoberta<br/>[HTTPS/JSON]"| gemini
    app -->|"robots.txt e listagens<br/>[HTTPS/HTML]"| sites

    classDef pessoa fill:#08427b,stroke:#052e56,color:#ffffff
    classDef conteiner fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef externo fill:#8a8a8a,stroke:#5f5f5f,color:#ffffff
    class usuario,visitante pessoa
    class web,app,banco,prometheus conteiner
    class gemini,sites externo
```

| Contêiner | Tecnologia | Onde está |
| --- | --- | --- |
| Interface web | React 19, TanStack Query, Zustand, Tailwind CSS 4 | `src/app/(portal)`, `src/app/login`, `src/components`, `src/store` |
| Aplicação servidor | Next.js 15 (App Router e Route Handlers), Node.js 22, Zod | `src/app/api`, `src/app/vitrine`, `src/server` |
| Banco de dados | PostgreSQL, schema `imovelink`, acessado sem ORM | `database/migrations` |
| Prometheus | Prometheus com regras de alerta | `monitoring/prometheus.yml`, `monitoring/alertas.yml` |

O PostgreSQL pode ficar hospedado no Supabase, mas só o banco é usado: autenticação, autorização e APIs são da própria aplicação. Sem `DATABASE_URL`, o catálogo usa dados em memória para desenvolvimento e testes, e a autenticação não funciona.

## Nível 3 — Componentes da aplicação servidor

O que existe dentro do contêiner "Aplicação servidor" e como uma requisição o atravessa.

```mermaid
flowchart TB
    web["<b>Interface web</b><br/>[Contêiner]"]

    subgraph app["Aplicação servidor [Contêiner: Next.js 15]"]
        paginas["<b>Páginas</b><br/>[Componente: App Router]<br/>Portal, login e vitrine<br/>renderizados no servidor"]
        rotas["<b>Route Handlers</b><br/>[Componente: Next.js]<br/>Recebem a requisição, validam a<br/>entrada com Zod e respondem"]
        auth["<b>Autenticação e autorização</b><br/>[Componente: auth.service, rbac]<br/>Valida a sessão e a permissão;<br/>fornece usuário, imobiliária e papel"]
        dominio["<b>Serviços de domínio</b><br/>[Componente: TypeScript]<br/>Imóveis e auditoria, busca, contatos,<br/>configurações"]
        crawler["<b>Agregação</b><br/>[Componente: crawler.service]<br/>robots.txt, descoberta do mapa de<br/>extração, coleta e paginação"]
        ia["<b>Cliente de IA</b><br/>[Componente: gemini.mjs]<br/>Chamada com prazo e resposta<br/>validada por schema"]
        repos["<b>Repositórios</b><br/>[Componente: TypeScript]<br/>Consultas parametrizadas<br/>e transações"]
        metricas["<b>Observabilidade</b><br/>[Componente: prom-client]<br/>Conta e cronometra cada rota;<br/>expõe /api/metrics"]
    end

    banco[("<b>Banco de dados</b><br/>[Contêiner: PostgreSQL]")]
    gemini["<b>Google Gemini</b><br/>[Sistema externo]"]
    sites["<b>Sites de imobiliárias</b><br/>[Sistema externo]"]
    prometheus["<b>Prometheus</b><br/>[Contêiner]"]

    web --> paginas
    web -->|"JSON/HTTPS"| rotas
    paginas --> auth
    paginas --> dominio
    rotas --> auth
    rotas --> dominio
    rotas --> crawler
    rotas --> metricas
    rotas -.->|"leituras simples"| repos
    paginas -.->|"leituras simples"| repos
    dominio --> ia
    crawler --> ia
    dominio --> repos
    crawler --> repos
    auth --> repos
    repos -->|"SQL"| banco
    ia -->|"HTTPS"| gemini
    crawler -->|"HTTPS"| sites
    prometheus -->|"HTTP"| metricas

    classDef componente fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef conteiner fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef externo fill:#8a8a8a,stroke:#5f5f5f,color:#ffffff
    class paginas,rotas,auth,dominio,crawler,ia,repos,metricas componente
    class web,banco,prometheus conteiner
    class gemini,sites externo
```

| Componente | Responsabilidade | Arquivos |
| --- | --- | --- |
| Páginas | Renderização no servidor; o layout do portal exige sessão | `src/app/(portal)/layout.tsx`, `src/app/vitrine/[slug]/page.tsx` |
| Route Handlers | Entrada e saída HTTP, validação com Zod, tradução de erros | `src/app/api/**/route.ts` |
| Autenticação e autorização | `requireSession`, senhas com scrypt, sessões revogáveis, permissões por papel | `src/server/services/auth.service.ts`, `src/lib/auth/rbac.ts` |
| Serviços de domínio | Regras de imóveis e auditoria, busca, qualificação de contato, configurações | `property.service.ts`, `ai-search.service.ts`, `lead-qualification.service.ts`, `lead.service.ts`, `settings.service.ts` |
| Agregação | Leitura respeitando `robots.txt`, mapa de extração comprovado, coleta determinística | `crawler.service.ts`, `crawler-fetch.ts`, `robots.ts`, `extraction-discovery.ts`, `listing-extraction.ts`, `pagination.ts` |
| Cliente de IA | Transporte para o Google Gemini, com prazo e validação da resposta | `gemini.mjs`, `property-query-ai.ts` |
| Repositórios | Único ponto de acesso ao banco; filtram sempre pela imobiliária | `src/server/repositories/*.repository.ts`, `src/server/database/postgres.ts` |
| Observabilidade | Métricas de runtime, banco e negócio | `src/server/observability/metrics.ts`, `src/app/api/metrics/route.ts` |

A dependência é de cima para baixo: rotas chamam serviços, serviços chamam repositórios, e só os repositórios falam com o banco. As setas tracejadas são as exceções: a vitrine e as rotas de imóveis, contatos e métricas consultam um repositório diretamente em leituras que não têm regra de negócio (achar a imobiliária pelo endereço, listar anúncios externos, contar registros). O passo a passo de cada fluxo, com diagramas de sequência, está em [User stories e fluxos](User-stories-e-fluxos); o modelo de dados está em [Arquitetura e requisitos](Arquitetura-e-requisitos).
