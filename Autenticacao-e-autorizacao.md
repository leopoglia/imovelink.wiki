# Autenticação e autorização

O login usa o PostgreSQL do projeto. Supabase Auth e a Data API não participam desse fluxo. A migration `002_authentication.sql` acrescenta `user_credentials`, `auth_sessions` e `auth_attempts` ao schema privado `imovelink`, preservando usuários e imóveis existentes.

## Primeiro acesso e troca de senha

As contas importadas não tinham senha; nenhuma senha padrão foi criada. Com `DATABASE_URL` e o certificado configurados, execute em um terminal interativo:

```bash
npm run db:migrate
npm run auth:set-password
```

Informe o e-mail de uma conta existente e uma senha de 12 a 128 caracteres. O terminal pede confirmação e não exibe a senha. A senha não deve ser colocada no comando, no `.env.local` ou no chat. O mesmo comando troca a senha de uma conta e encerra todas as suas sessões em uma transação. Execute-o somente em um ambiente administrado por alguém autorizado a gerenciar essas contas.

O endpoint público `REGISTER` demonstrativo foi desativado: não é possível assumir uma conta existente, escolher um papel ou entrar numa imobiliária informando seu nome. O provisionamento de novos usuários, convites, recuperação por e-mail e troca de senha pelo portal são fluxos futuros; o comando gerencia as contas já cadastradas.

## Senhas e sessões

- Hash com `scrypt`, salt aleatório de 16 bytes e parâmetros N=32768, r=8, p=3. A comparação usa `timingSafeEqual`. Credenciais ficam separadas do perfil retornado ao navegador.
- Tokens aleatórios de 32 bytes. O banco armazena apenas SHA-256 desses tokens. Eles não aparecem no JSON da API nem no localStorage.
- Cookie de sessão `HttpOnly`, `SameSite=Lax`, `Path=/` e `Secure` em produção. A sessão dura no máximo 12 horas.
- Acessos recentes usam outro cookie HttpOnly, restrito a `/api/auth`, com até três tokens de 30 dias. Nome, e-mail e identificador no localStorage são apenas histórico visual e não autorizam login.
- Cada entrada recente precisa de um token válido no banco; os antigos exemplos e cookies demonstrativos não autorizam acesso. A entrada recente emite uma nova sessão e encerra a sessão de navegação anterior.
- Logout revoga a sessão e os acessos lembrados deste navegador no servidor, limpa os cookies e o cache de consultas da interface. Reutilizar uma cópia desses tokens não restaura o acesso. Outros dispositivos permanecem conectados até expirar ou trocar a senha pelo comando.
- Sessões derivadas de um acesso lembrado verificam também sua origem no banco. Isso impede que um acesso revogado continue válido por meio de uma sessão já emitida.
- Cada requisição recarrega o usuário e verifica se ele continua ativo, qual seu papel e a qual imobiliária pertence.

Há limite persistente de dez tentativas de login por e-mail em uma janela de 15 minutos. Ele conta entradas corretas e incorretas, e não é reiniciado ao reiniciar o servidor. A mensagem de senha incorreta é a mesma para contas inexistentes, sem credencial ou inativas. Isso não substitui limites de tráfego no proxy durante a publicação.

## Rotas protegidas

O layout `(portal)` valida a sessão no servidor e redireciona visitantes ao login. As URLs das páginas não mudaram.

| Operação | Regra |
| --- | --- |
| Listar imóveis e buscar | Sessão válida e permissão de consulta |
| Cadastrar ou editar imóvel | Permissão do papel autenticado; imobiliária e autor vêm da sessão |
| Excluir imóvel | Apenas gestor/super administrador, dentro da própria imobiliária |
| Auditoria | Consulta autenticada; autor das alterações vem da sessão |
| Perfil | Somente o próprio usuário |
| Configurações da imobiliária | Somente gestor/super administrador, dentro da própria imobiliária |

`tenantId`, `userId`, `userName` e `userRole` enviados como identidade nas APIs privadas não concedem autoridade. Não há troca de imobiliária pelo cliente, inclusive para `SUPER_ADMIN`. IDs de imóveis são consultados junto ao tenant da sessão. Edições não aceitam campos de identidade ou reatribuição de corretor. O backend valida os dados editáveis com Zod.

Vitrines e captação de contato em `POST /api/leads` continuam públicas, conforme o fluxo do produto. Esse endpoint recebe o destino do contato, escolhe um responsável da própria imobiliária e não oferece leitura, edição ou exclusão de contatos existentes.

Requisições privadas que alteram dados e ações de autenticação exigem JSON e recusam origens diferentes/cross-site. Em produção atrás de proxy, configure `APP_ORIGIN` com a origem HTTPS pública exata, sem barra final. Respostas de identidade e consultas privadas usam `Cache-Control: no-store`.

## Verificar

`npm test` usa mocks e dados em memória; não conecta ao Supabase. Os testes cobrem senha incorreta, hash, cookies, acesso sem sessão, papel forjado, escopo por imobiliária, expiração/revogação e logout.

Há também uma verificação de integração opcional, com servidor de produção local na porta 3001:

```bash
npm run build
npm start -- --port 3001
```

Em outro terminal:

```bash
node --env-file-if-exists=.env.local scripts/auth-smoke.mjs
```

Ela cria imobiliárias e contas temporárias com UUIDs e senha aleatória em memória, verifica as APIs reais e remove esses registros em `finally`. Não usa nem altera a senha de contas reais. Se o processo for interrompido à força, as contas com e-mail `auth-check-…@example.invalid` e suas imobiliárias precisam ser revisadas antes da remoção administrativa.

A migration 003 converte `user_id` também em credenciais e sessões, preservando hashes e tokens existentes. A leitura de acessos recentes converte IDs legados com a mesma regra para manter acessos já autorizados, sem dispensar a validação do token no banco.

Na publicação ainda precisam ser configurados HTTPS/proxy, retenção e limpeza de sessões/tentativas expiradas, monitoramento e deploy. Essa implementação não equivale a uma auditoria externa de segurança.

## Validação da implementação

Em 10/11/2026, passaram 99 testes unitários/de interface, typecheck e build de produção. A verificação contra o PostgreSQL configurado confirmou redirecionamento das páginas privadas, rejeição das sete operações privadas sem sessão, senha incorreta, isolamento entre imobiliárias, autor da auditoria, papel atualizado no banco, bloqueio de usuário inativo, expiração, entrada recente, logout e limite de tentativas. Os registros temporários foram removidos e as contagens originais foram preservadas. O comando interativo também foi testado com uma conta temporária, incluindo login com a senha definida e armazenamento somente do hash.

Referências: [OWASP — armazenamento de senhas](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html), [OWASP — sessões](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) e [Node.js — scrypt](https://nodejs.org/docs/latest-v22.x/api/crypto.html#cryptoscryptpassword-salt-keylen-options-callback).
