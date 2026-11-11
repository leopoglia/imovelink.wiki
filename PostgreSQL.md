# PostgreSQL hospedado no Supabase

O servidor usa o driver PostgreSQL e suas próprias tabelas no schema `imovelink`. Não usa Supabase Auth, Storage, SDK JavaScript ou a Data API. URL pública e chave publishable não são necessárias para essa conexão.

## Configurar

No projeto Supabase, abra **Connect → Session pooler** e copie a URI PostgreSQL. Substitua a senha indicada pela senha do banco, codificando caracteres especiais da senha para uso em uma URL.

No `.env.local`, configure:

```dotenv
DATABASE_URL="cole_aqui_a_uri_postgresql_do_session_pooler"
DATABASE_SSL_CA_FILE=database/certificates/supabase-prod-ca-2021.crt
```

Não use `NEXT_PUBLIC_DATABASE_URL`. O arquivo `.env.local` é ignorado pelo Git. A aplicação verifica o certificado TLS do banco; não desative essa verificação para resolver erros de conexão.

O certificado público incluído foi obtido do [endereço oficial usado pelo painel Supabase](https://github.com/supabase/supabase/blob/master/apps/studio/hooks/custom-content/custom-content.json): `https://supabase-downloads.s3-ap-southeast-1.amazonaws.com/prod/ssl/prod-ca-2021.crt`. Sua impressão SHA-256 é `807025AD50D4ED219D2C9C7D299C004F824EB00CF7F65AFEF607D07B72E6CAFA`, com validade até 26/04/2031. Não é uma chave privada. `DATABASE_SSL_CA_FILE` instrui tanto o backend quanto os comandos de banco a confiar nessa CA, mantendo `rejectUnauthorized: true`. Em deploy, inclua o arquivo junto à aplicação; a configuração do Next.js o inclui no rastreamento de arquivos.

## Criar e conferir

```bash
npm run db:check
npm run db:migrate
npm run db:import
```

- `db:check` testa a conexão e informa se as tabelas já existem, sem mostrar credenciais.
- `db:migrate` aplica a migration versionada em transação. Uma segunda execução reconhece o checksum e não reaplica a mesma migration.
- `db:import` lê `data/database.json` e importa o conteúdo em uma única transação. Exige que as cinco tabelas de destino estejam vazias e não altera o arquivo original. Uma falha reverte toda a importação.

A importação mantém os UUIDs existentes, aplica as duas substituições de imobiliárias da migration 004 e converte identificadores demonstrativos inválidos de forma determinística, em uma cópia em memória. O arquivo original não é reescrito. Campos antigos sem uso, como planos de assinatura, não são importados. Imobiliárias, usuários, imóveis e contatos têm relações no banco; a auditoria preserva o identificador do imóvel após sua exclusão.

## Identificadores UUID

A migration `003_uuid_identifiers.sql` converte as 15 colunas de identidade/referência de domínio para o tipo nativo `uuid`. UUIDs já válidos são preservados. Para os IDs legados, usa UUIDv8 determinístico derivado de SHA-256 com o prefixo `imovelink:<entidade>:`; a importação e os dados de demonstração usam a mesma função em `identifiers.mjs`. Isso mantém os vínculos entre registros e os identificadores embutidos nos estados anterior/novo da auditoria, inclusive de imóveis já excluídos.

Novos registros continuam usando UUIDv4 (`crypto.randomUUID()` na aplicação e `gen_random_uuid()` como padrão das cinco tabelas de entidades). Códigos como `IMV-103`, slugs, versões de migration e hashes de tokens são textos por sua própria finalidade. No TypeScript e nas respostas JSON, UUIDs são representados por strings.

A conversão ocorre em uma transação: bloqueia as tabelas, salva as definições das chaves estrangeiras, converte as colunas e recria/valida os vínculos. Se não conseguir obter os bloqueios em cinco segundos ou encontrar uma referência externa não prevista, cancela sem deixar alterações parciais.

Antes da aplicação, foi executada uma simulação com rollback, comparando o conteúdo completo de cada tabela após normalizar apenas os IDs. A simulação também criou credenciais, sessões e auditoria de imóvel excluído temporários. Após a aplicação, a comparação de hashes confirmou que os dados esperados foram preservados; o arquivo JSON original manteve seu hash. Para conferir os tipos e vínculos atuais:

```bash
node --env-file-if-exists=.env.local scripts/verify-uuid-migration.mjs
```

Referência do tipo: [PostgreSQL — UUID](https://www.postgresql.org/docs/current/datatype-uuid.html).

A migration `004_replace_demo_tenant_ids.sql` substitui somente os dois UUIDs repetitivos das imobiliárias de demonstração por UUIDv4 gerados aleatoriamente. As substituições ficam fixadas na migration e na normalização da importação, mantendo instalações e dados locais coerentes. Todas as referências e os campos `tenantId` nos snapshots de auditoria são atualizados na mesma transação, sem alterar nomes, códigos ou outros dados. A migração foi simulada com rollback e verificada por comparação de conteúdo antes e depois.

Com `DATABASE_URL` configurada, os repositórios passam a consultar o PostgreSQL. Falhas de conexão não provocam retorno silencioso ao JSON. Sem essa variável, o modo local de desenvolvimento continua usando JSON. Os testes unitários forçam a variável vazia para não acessar seu banco real.

## Responsabilidades do projeto

As consultas são parametrizadas, atualizações filtram campos permitidos e alterações de imóvel/auditoria usam a mesma transação. A geração de códigos de imóveis é serializada por imobiliária para evitar duplicidade em cadastros simultâneos.

A migration `002_authentication.sql` adiciona credenciais, sessões e controle de tentativas. As APIs privadas validam a sessão e as permissões no backend; o schema privado é uma camada adicional. Defina a senha de uma conta importada com `npm run auth:set-password`. Consulte [AUTENTICACAO.md](Autenticacao-e-autorizacao).

Referência: [conexão PostgreSQL do Supabase](https://supabase.com/docs/guides/database/connecting-to-postgres).

## Validação em 10/11/2026

A conexão pelo Session pooler foi validada com certificado CA e verificação TLS. A migration 001 foi aplicada e a importação inicial gravou 2 imobiliárias, 3 usuários, 8 imóveis, 6 contatos e 8 registros de auditoria. O hash do arquivo local permaneceu igual antes e depois da importação.

Na integração inicial foram verificadas a leitura dos imóveis e configurações pelas APIs, a busca sobre o catálogo PostgreSQL e a renderização da vitrine. Posteriormente, a autenticação demonstrativa foi substituída por sessões no banco. As novas verificações estão descritas em [AUTENTICACAO.md](Autenticacao-e-autorizacao). Os papéis públicos `anon` e `authenticated` não têm acesso ao schema `imovelink`.

A build de produção foi verificada; o certificado está incluído nos arquivos rastreados do servidor e a senha do banco não aparece nos bundles JavaScript do navegador.
