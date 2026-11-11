# Busca inteligente: implementação atual

A página `/busca-ia` recebe uma descrição livre, consulta `/api/search/ai` e lista imóveis do portfólio da imobiliária. Não realiza uma busca automática ao abrir a tela.

## Interpretação com IA

Crie uma chave em [Google AI Studio](https://aistudio.google.com/apikey), configure o `.env.local` e reinicie o servidor:

```dotenv
GEMINI_API_KEY=sua_chave_privada
GEMINI_MODEL=gemini-3.5-flash-lite
```

O modelo pode ser alterado para outro modelo Gemini com saída estruturada disponível para o projeto Google. Como alternativa, o backend aceita `GOOGLE_API_KEY`; se ambas existirem, `GEMINI_API_KEY` tem preferência. Nunca use uma variável `NEXT_PUBLIC_` para a chave. As antigas variáveis `DEEPSEEK_*` não são utilizadas.

O adaptador `src/server/services/property-query-ai.ts` define os critérios esperados e valida a resposta com Zod. O transporte `gemini.mjs` chama `POST https://generativelanguage.googleapis.com/v1beta/models/{modelo}:generateContent`, com a chave no cabeçalho `x-goog-api-key`. A chave não aparece na URL nem é devolvida ao navegador. A chamada usa JSON Schema (`responseJsonSchema`) e `responseMimeType: application/json`; respostas incompletas, bloqueadas ou fora do schema são recusadas.

Somente a descrição digitada e os nomes dos bairros do catálogo da imobiliária são enviados ao Google; imóveis, valores individuais, corretores, contatos e credenciais do banco não são incluídos no contexto. A lista de bairros é limitada a 200 nomes distintos. O prazo é de 15 segundos, e o cancelamento da requisição da busca é propagado para a chamada ao provedor. Não são feitas tentativas automáticas adicionais.

Referências: [Gemini — geração de conteúdo](https://ai.google.dev/api/generate-content), [saídas estruturadas](https://ai.google.dev/gemini-api/docs/structured-output), [chaves](https://ai.google.dev/gemini-api/docs/api-key) e [modelo padrão](https://aistudio.google.com/docs/models/gemini-3.5-flash-lite).

Para testar uma chamada externa real sem acessar o banco:

```bash
npm run ai:check
```

O comando verifica a extração de um teto de preço em JSON e só confirma sucesso após validar o resultado. Não mostra a chave. Diferencia ausência de configuração, chave recusada, modelo indisponível, cota/limite de uso e timeout. Essa verificação consome uma chamada à API e depende das permissões, cotas e condições do projeto Google. Ela comprova a comunicação e o formato estruturado; a integração completa com filtros e catálogo também é coberta pelos testes do serviço.

## Consulta ao estoque

O modelo apenas interpreta a busca. A seleção de imóveis ocorre no servidor, sobre o catálogo retornado pelo repositório para a imobiliária da sessão autenticada. O `tenantId` enviado pelo cliente não define esse acesso. Os imóveis exibidos e suas justificativas são derivados desse catálogo; o modelo não gera anúncios.

Filtros obrigatórios: tipo, finalidade, faixa de preço, mínimos de quartos/suítes/vagas, bairro, comodidades exigidas e comodidades excluídas. Imóveis vendidos e inativos não são recomendados. O controle de disponibilidade permite incluir os reservados.

Localização exata restringe o bairro; proximidade permite até 3,5 km de centros de bairros conhecidos. A distância é aproximada, calculada com Haversine e coordenadas de referência, não distância por ruas nem geocodificação de endereços.

Entre os imóveis que satisfazem os filtros, a ordenação considera preferências textuais e proximidade. A pontuação interna é `65 + 0,25 × aderência textual + 0,10 × aderência geográfica`, com desempate pelo preço. Não é uma probabilidade estatística de adequação; por isso a interface não apresenta uma porcentagem de compatibilidade.

## Sem credencial ou durante falhas

Sem chave, a extração é feita por regras de texto e expressões regulares. Se a API falhar, exceder o prazo ou retornar dados inválidos, a busca usa essas regras locais e informa a situação na tela. Esse modo não equivale à interpretação por LLM e tem menos capacidade de entender sinônimos, ambiguidades e preferências complexas.

A interface respeita o texto enviado ao alternar disponibilidade, cancela requisições anteriores e descarta respostas de outra imobiliária após uma troca de contexto. A cópia de um imóvel só é confirmada após sucesso da área de transferência.

## Limites desta versão

- Os repositórios usam PostgreSQL quando `DATABASE_URL` está configurada, e JSON no modo local sem essa variável. A configuração e a importação do banco são descritas em [POSTGRESQL.md](PostgreSQL).
- Não há geração de embeddings ou execução da RPC de pgvector/PostGIS nesta busca.
- A rota exige sessão válida e permissão de consulta. O modelo não recebe nem escolhe imobiliária, usuário ou permissões.
- Testes automatizados usam respostas simuladas e desabilitam chaves externas. Para afirmar que o provedor está ativo em um ambiente, execute `npm run ai:check` com a chave desse ambiente e confirme uma busca com `interpretation.mode: ai`.

## Verificação automatizada

```bash
npm run typecheck
npm test -- src/__tests__/gemini.test.ts src/__tests__/ai-search.test.ts src/__tests__/ai-search-api.test.ts src/__tests__/ai-search-page.test.ts
```

Esses testes usam um repositório simulado, sem resetar o banco local. Verificam extração, filtros, isolamento do catálogo, resposta da IA, falhas, validação da API, interface, disponibilidade, cópia e descarte de respostas antigas. A aprovação destes testes não representa uma medida de cobertura de todo o projeto.
