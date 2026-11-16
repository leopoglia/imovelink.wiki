# Deploy

O Imovelink é publicado no **Azure App Service** pelo próprio pipeline do GitHub Actions. Não há publicação manual: todo push na `main` que passa pelos portões de qualidade vai para produção.

- **Endereço público:** <https://imovelink.site>
- **Vitrine de exemplo:** <https://imovelink.site/vitrine/catolica-prime-imoveis>
- **Workflow:** [`.github/workflows/ci.yml`](https://github.com/leopoglia/imovelink/blob/main/.github/workflows/ci.yml)
- **Execuções:** [Actions](https://github.com/leopoglia/imovelink/actions)

## Como o deploy acontece

```mermaid
flowchart LR
    push[Push ou merge na main] --> qualidade
    subgraph qualidade[Job: qualidade e testes]
        direction TB
        a[Typecheck] --> b[ESLint] --> c[Testes com portão de cobertura] --> d[SonarCloud] --> e[Build]
    end
    qualidade -->|passou| deploy
    subgraph deploy[Job: deploy]
        direction TB
        f[Build standalone] --> g[Monta o pacote] --> h[Publica no App Service] --> i[Confere /login no ar]
    end
    deploy --> azure[(Azure App Service)]
```

1. **Qualidade e testes.** Roda em todo push e em todo pull request: typecheck, ESLint, testes com portão de cobertura, análise do SonarCloud e build.
2. **Deploy.** Roda somente em push na `main` e somente se o job anterior passou. Pull requests nunca publicam.
3. **Build standalone.** O `next.config.ts` usa `output: "standalone"`, que gera em `.next/standalone` um servidor Node autocontido, só com as dependências usadas em produção.
4. **Pacote.** O servidor standalone não inclui os arquivos estáticos; o job copia `public/` e `.next/static/` para dentro dele e confere que `server.js` e o certificado do banco estão presentes.
5. **Publicação.** A action `azure/webapps-deploy` envia o pacote ao App Service, que inicia a aplicação com `node server.js`.
6. **Verificação.** O job consulta `/login` no endereço público até receber HTTP 200. Se a aplicação não responder, o job falha e o pipeline fica vermelho.

## Infraestrutura

| Item | Valor |
| --- | --- |
| Provedor | Microsoft Azure (assinatura Azure for Students) |
| Serviço | App Service, Linux, plano B1 |
| Região | Brazil South |
| Runtime | Node.js 22 LTS |
| Comando de inicialização | `node server.js` |
| Banco de dados | PostgreSQL hospedado no Supabase, acessado por TLS |
| Domínio | `imovelink.site`, registrado na Hostinger, com certificado HTTPS gerenciado pelo App Service |
| Domínio padrão do Azure | `imovelink-dqdhcwgpatffc8fz.brazilsouth-01.azurewebsites.net` |

## Configuração do App Service

Em **Configurações → Variáveis de ambiente**:

| Variável | Valor | Segredo |
| --- | --- | --- |
| `DATABASE_URL` | URI do PostgreSQL (Session pooler do Supabase) | Sim |
| `DATABASE_SSL_CA_FILE` | `database/certificates/supabase-prod-ca-2021.crt` | Não |
| `GEMINI_API_KEY` | Chave do Google Gemini | Sim |
| `GEMINI_MODEL` | `gemini-3.5-flash-lite` | Não |
| `APP_ORIGIN` | Endereço público, sem barra final | Não |
| `HOSTNAME` | `0.0.0.0` | Não |
| `SCM_DO_BUILD_DURING_DEPLOYMENT` | `false` | Não |

`HOSTNAME=0.0.0.0` faz o servidor escutar em todas as interfaces do contêiner. `SCM_DO_BUILD_DURING_DEPLOYMENT=false` impede o Azure de refazer o build: o pacote já chega pronto do pipeline.

Em **Configurações → Configuração**:

- **Configurações de pilha → Comando de inicialização:** `node server.js`
- **Configurações gerais → Credenciais de Publicação da Autenticação Básica SCM:** ativado, para o perfil de publicação funcionar

## Domínio próprio

O domínio `imovelink.site` aponta para o App Service por registros criados no DNS da Hostinger:

| Tipo | Nome | Valor |
| --- | --- | --- |
| A | `@` | `20.206.176.3` |
| A | `@` | `191.235.228.40` |
| TXT | `asuid` | ID de verificação de domínio do App Service |

Os endereços IP e o ID de verificação aparecem em **Configurações → Domínios personalizados**. Depois que o DNS propaga, o domínio é adicionado nessa mesma tela com **Certificado Gerenciado do Serviço de Aplicativo**, que emite e renova o certificado HTTPS sem custo.

`APP_ORIGIN` precisa ser exatamente o endereço usado pelos usuários (`https://imovelink.site`): as rotas que alteram dados recusam requisições de outra origem. Por isso o login só funciona pelo domínio próprio; o domínio padrão do Azure continua servindo as páginas, mas não aceita envio de formulários.

## Configuração do GitHub

Em **Settings → Secrets and variables → Actions**:

| Tipo | Nome | Conteúdo |
| --- | --- | --- |
| Secret | `AZURE_WEBAPP_PUBLISH_PROFILE` | Perfil de publicação baixado na Visão geral do App Service |
| Variable | `AZURE_WEBAPP_NAME` | Nome do App Service |
| Variable | `AZURE_WEBAPP_URL` | Endereço público, sem barra final |

Sem `AZURE_WEBAPP_NAME` o job de deploy é pulado e o restante do pipeline segue normalmente. Nenhum segredo fica no repositório.

## Reproduzir em outra conta

1. Criar um Aplicativo Web no Azure: publicação por código, Node 22 LTS, Linux.
2. Preencher as variáveis de ambiente e o comando de inicialização das tabelas acima.
3. Ativar a autenticação básica de publicação e baixar o perfil de publicação.
4. Cadastrar o secret e as duas variáveis no repositório do GitHub.
5. Aplicar as migrations no banco: `npm run db:migrate` (veja [PostgreSQL](PostgreSQL)).
6. Fazer um push na `main`. O pipeline publica e confere o endereço.

## Conferir e reverter

- **Conferir:** abrir `/login` e uma vitrine no endereço público; a execução correspondente em [Actions](https://github.com/leopoglia/imovelink/actions) mostra cada etapa.
- **Logs da aplicação:** no App Service, em **Monitoramento → Fluxo de log**.
- **Reverter:** reverter o commit na `main` (`git revert`) e enviar; o pipeline publica a versão anterior passando pelos mesmos portões.

## Monitoramento em produção

O endpoint `/api/metrics` continua exposto no endereço público. O Prometheus roda fora do App Service e pode coletar dele apontando o alvo para o endereço acima. Detalhes em [Monitoramento](Monitoramento).
