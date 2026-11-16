# Imovelink

Gestão de imóveis, busca em linguagem natural, vitrine pública e agregação de anúncios de outros sites, em uma única aplicação Next.js 15 com PostgreSQL.

O frontend e o backend vivem no mesmo projeto: as páginas usam o App Router, as APIs são Route Handlers, os serviços concentram as regras de negócio e os repositórios concentram leitura e gravação.

## Documentação

| Página | Conteúdo |
| --- | --- |
| [Arquitetura e requisitos](Arquitetura-e-requisitos) | Escopo funcional (RF01–RF10), diagrama de componentes, modelo lógico e decisões |
| [Diagramas C4](Diagramas-C4) | Arquitetura em três níveis: contexto, contêineres e componentes |
| [User stories e fluxos](User-stories-e-fluxos) | Atores, 14 histórias com critérios de aceite e cinco fluxos de negócio de ponta a ponta |
| [Autenticação e autorização](Autenticacao-e-autorizacao) | Senhas, sessões, papéis, rotas protegidas e primeiro acesso |
| [Busca inteligente](Busca-inteligente) | Interpretação da consulta, integração com Google Gemini e modo local por regras |
| [Agregação de anúncios](Agregacao-de-anuncios) | Como o crawler descobre, coleta e exibe anúncios de outros sites |
| [PostgreSQL](PostgreSQL) | Conexão, certificado TLS, migrations e importação de dados |
| [Monitoramento](Monitoramento) | Métricas expostas, coleta pelo Prometheus e regras de alerta |
| [Escopo e mudanças em relação à RFC](Escopo-e-mudancas-em-relacao-a-RFC) | O que foi proposto, o que foi entregue e o motivo de cada diferença |
| [Deploy](Deploy) | Publicação no Azure App Service pelo pipeline, configuração e como reproduzir |

**Aplicação no ar:** <https://imovelink.site>

## Stack

- **Next.js 15** (App Router, SSR e Route Handlers) e **React 19**
- **TypeScript** em modo estrito
- **PostgreSQL** acessado por consultas parametrizadas, sem ORM
- **Zod** para validação nas bordas, **TanStack Query** para consultas e mutações, **Zustand** para estado de interface
- **Vitest** e **Testing Library** para os testes
- **GitHub Actions** executando typecheck, lint, testes com portão de cobertura, SonarCloud, build e deploy no Azure App Service

## Como executar

```bash
npm install
cp .env.example .env.local   # preencha DATABASE_URL
npm run db:migrate
npm run db:import
npm run dev
```

A aplicação sobe em `http://localhost:3000` e a vitrine pública fica em `/vitrine/[slug]`.

Para definir a senha de uma conta, use `npm run auth:set-password` em um terminal interativo — não existe senha padrão. Os detalhes estão em [Autenticação e autorização](Autenticacao-e-autorizacao).

## Verificar

```bash
npm run typecheck
npm test
npm run build
```
