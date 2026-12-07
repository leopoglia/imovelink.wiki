# Agregação de anúncios de outros sites

O Imovelink não indexa apenas o portfólio da imobiliária: ele agrega anúncios publicados por outros sites e os apresenta junto aos próprios, sempre identificados. Esta página descreve como isso funciona e por que foi construído assim.

Na tela, a funcionalidade se chama **Anúncios do mercado**. "Crawler" é o nome técnico da parte que lê os sites, e continua no código (`crawler.service.ts`, permissão `crawler:manage`, rota `/crawler`).

## Princípio: indexar e apontar, não copiar

Guardamos apenas **dados factuais** — preço, bairro, cidade, quartos, vagas, área — mais o **endereço do anúncio na origem** e o **endereço da foto**. Nenhum arquivo é copiado: a imagem continua sendo servida pelo site que publicou, e o clique leva o usuário para lá.

Isso está materializado no schema: a tabela `imovelink.external_listings` **não tem coluna para descrição nem para o arquivo da foto**. Mesmo que alguém quisesse copiar conteúdo depois, não haveria onde guardar.

A separação também protege o domínio próprio. Anúncios externos **não entram em `imovelink.properties`**, porque essa tabela tem `tenant_id`, controle de permissão e trilha de auditoria. Registrar "alteração" porque um concorrente mudou o preço corromperia o significado da auditoria, e um corretor não deve editar o imóvel de outra imobiliária.

## Descobrir como ler um site

Cada portal estrutura o HTML do seu jeito, então não há um extrator único. A descoberta separa **descobrir como extrair** de **extrair**:

1. O gestor informa o endereço da listagem.
2. O sistema lê o `robots.txt` da origem e **só prossegue se o caminho for permitido**.
3. A página é baixada e condensada: saem `script`, `style`, `svg` e atributos irrelevantes; ficam estrutura, classes e rótulos.
4. O Google Gemini recebe esse recorte e propõe um **mapa de extração** — os seletores CSS de cada campo.
5. O mapa é validado por schema Zod e, principalmente, **aplicado ao próprio HTML que o originou**. Se não extrair nenhum anúncio, é recusado.
6. A amostra extraída volta para o gestor conferir antes de salvar.

A proposta do modelo nunca é aceita no escuro: ela é comprovada contra a página real e depois aprovada por uma pessoa. O HTML é enviado como **dado**, com instrução explícita para ignorar qualquer texto dentro dele que tente dar ordens ao modelo.

```mermaid
flowchart LR
    Gestor[Gestor informa a URL] --> Robots{robots.txt permite?}
    Robots -- não --> Recusa[Recusado]
    Robots -- sim --> Baixa[Baixa e condensa o HTML]
    Baixa --> Modelo[Gemini propõe o mapa]
    Modelo --> Prova{Extrai anúncios do próprio HTML?}
    Prova -- não --> Recusa
    Prova -- sim --> Amostra[Amostra para conferência]
    Amostra --> Salva[(external_sources)]
```

## Coletar não usa IA

Uma vez salvo o mapa, a coleta apenas o reaplica. Dado o mesmo HTML e o mesmo mapa, o resultado é sempre igual — é função determinística, testada com fixtures de páginas reais. A IA entra uma vez por site, não a cada coleta.

Se a página mudar de estrutura e o mapa salvo parar de encontrar anúncios, a coleta registra a falha na fonte e pede nova análise.

## Paginação por tentativa verificada

Listagens continuam em outras páginas, e cada site usa um formato. O sistema testa candidatos conhecidos — `-pagina-{n}`, `/page/{n}`, `?page={n}`, `?pagina={n}` — contra a página 2 e **só aceita o padrão que trouxer anúncios ausentes da primeira**. Um padrão errado normalmente devolve a página inicial de novo, e a comparação de URLs detecta isso.

A coleta percorre até um teto configurável por fonte, parando antes se uma página não trouxer nada novo, e respeita o `Crawl-delay` declarado no `robots.txt`.

## Anúncio que saiu da origem

Quando a coleta lê a listagem até o fim, os anúncios da fonte que não apareceram são marcados com `removed_at` em vez de apagados. Eles somem da lista de outros sites e da busca; se voltarem a aparecer numa coleta, a marca sai.

A leitura só conta como completa quando a listagem acabou antes do teto: uma página repetida, sem anúncios novos ou inexistente (404). Se o teto de páginas acabar antes, ou se uma página falhar por tempo, rede ou bloqueio, nada é marcado, porque o anúncio ausente pode só não ter sido lido. Fonte sem padrão de paginação também nunca conta como completa: uma página única pode ser uma seleção, como a página inicial de um site com imóveis em destaque, e um imóvel que só saiu dos destaques seria acusado sem ter saído do site. A tela Anúncios do mercado informa, depois de "Coletar", quantos anúncios saíram ou que a conferência não foi feita.

O imóvel trazido para a carteira guarda o endereço do anúncio em `properties.source_listing_url`. Se esse anúncio sair da origem, o card do imóvel em Imóveis mostra "Saiu do site de origem. Confira se foi vendido.", com o link do anúncio, enquanto o imóvel estiver disponível ou reservado. O status não muda sozinho: um anúncio pode sair por ter sido pausado ou por mudança no site. O anúncio que já virou imóvel da carteira também não aparece de novo como externo.

## Venda e locação

Um aluguel tem valor mensal. Sem distinguir a finalidade, R$ 2.500 por mês competiria com imóveis à venda numa busca por "até 300 mil". Por isso cada fonte declara se é venda ou locação — sugerido automaticamente pela URL e confirmado pelo gestor — e a busca respeita esse critério.

## Limites conhecidos

- **Sites que carregam anúncios por JavaScript não funcionam.** O coletor lê o HTML servido; se os imóveis só aparecem depois que o navegador executa scripts, não há o que extrair. A interface explica isso quando detecta o caso. Atender esses sites exigiria um navegador headless.
- **Sites podem recusar o coletor.** Um `403` ou `429` é o site declarando que não quer leitura automatizada, e isso é respeitado — não há tentativa de disfarçar o agente.
- O coletor se identifica como `ImovelinkBot` com link do repositório.

## Onde isso aparece

| Tela | O que mostra |
| --- | --- |
| `/crawler` | Tela "Anúncios do mercado": cadastro de fontes, amostra para conferência e coleta. Restrito a gestor e super administrador pela permissão `crawler:manage` |
| `/imoveis` | Anúncios externos no mesmo grid dos próprios, com borda tracejada, selo da origem e link de volta |
| `/busca-ia` | Resultados externos misturados aos próprios, ordenados por relevância |
| `/` | Contagem de anúncios indexados |

A vitrine pública **não** exibe anúncios de terceiros.

## Tabelas

`imovelink.external_sources` guarda a fonte: nome, URL da listagem, mapa de extração em JSONB, logo, finalidade, template de paginação, teto de páginas, estado e o resultado da última coleta.

`imovelink.external_listings` guarda cada anúncio indexado, com chave única `(tenant_id, url)` — a URL identifica o imóvel, então duas fontes que encontrem o mesmo anúncio atualizam a mesma linha em vez de duplicá-la. `first_seen_at` e `last_seen_at` permitem saber há quanto tempo um imóvel está anunciado, e `removed_at` marca o anúncio que saiu da origem.

Migrations: `005` cria as tabelas, `006` acrescenta paginação, `007` troca a chave para `(tenant_id, url)` deduplicando o que já existia, `008` acrescenta a foto, `009` o logo da fonte, `010` a finalidade e `011` a marca de anúncio que saiu da origem e o vínculo do imóvel com o anúncio de onde veio. A `011` liga os imóveis trazidos antes dela pela foto, quando exatamente um anúncio tem aquela foto.
