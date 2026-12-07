# Roteiro da demonstração

Passos para mostrar a agregação de anúncios e o aviso de anúncio que saiu da origem. A primeira parte usa o sistema em produção; a segunda roda localmente e não depende de nenhum site real tirar um anúncio do ar.

## 1. Coleta em produção

1. Entrar em <https://imovelink.site> com uma conta de gestor e abrir **Anúncios do mercado**.
2. Em **Nova fonte**, colar a listagem de venda de uma imobiliária, por exemplo `https://imobiliariaurbana.com.br/comprar`, e clicar em **Analisar**. O sistema confere o `robots.txt`, a IA propõe como ler a página e o mapa só é aceito se extrair anúncios do próprio HTML. A tela mostra a amostra e o padrão de paginação encontrado (`?page={n}`).
3. Escolher a finalidade **Venda**, o teto de páginas e **Salvar fonte**.
4. Clicar em **Coletar** (ou **Atualizar**, numa fonte já coletada). A coleta não usa IA: reaplica o mapa salvo, página por página. Ao fim aparece o resumo, por exemplo "341 anúncios coletados. Nenhum anúncio saiu do site.".
5. Em **Imóveis**, os anúncios aparecem junto da carteira, marcados como de outro site. **Trazer para a carteira** abre o cadastro já preenchido com os dados do anúncio.

Fontes cadastradas em 24/11/2026: Poder Imóveis, Piermann (página inicial), Urbana Imóveis, Dual Imobiliária e Atlanta Imóveis (apartamentos e casas), somando 1.180 anúncios.

Perguntas prováveis e onde está a resposta:

| Pergunta | Resposta curta |
| --- | --- |
| Por que a Piermann não tem paginação? | O botão "Mostrar mais" do site faz POST em `/busca`, e o `robots.txt` deles proíbe `/busca`. O crawler respeita a regra e lê só a página inicial. |
| Por que a Dual não conferiu o que saiu? | O teto de 40 páginas acabou antes do fim da listagem. Um anúncio ausente pode só não ter sido lido, então nada é marcado. |
| Por que não coletar Zap, VivaReal ou Imovelweb? | Os termos de uso desses portais proíbem a coleta, e eles bloqueiam robôs. O produto indexa sites de imobiliárias. |
| A IA lê todos os anúncios? | Não. A IA só ajuda a descobrir como ler a página, uma vez por site. A coleta é determinística. |

## 2. Anúncio que saiu da origem

Em produção, o aviso só aparece quando uma imobiliária de fato tira do ar um anúncio que você trouxe para a carteira. Para mostrar o fluxo inteiro sob comando, há um teste de ponta a ponta:

```bash
npm run demo
```

Ele usa a coleta, a extração, a paginação, o repositório e a API reais, sobre o catálogo em memória. Só a ida à internet é simulada, para que o anúncio possa sair do ar e voltar. A saída lista os passos, na ordem:

1. A primeira coleta lê as duas páginas do site e indexa 3 anúncios.
2. O corretor traz o anúncio A2 para a carteira, e ele deixa de aparecer como externo.
3. A outra imobiliária vende o A2; a coleta seguinte nota a ausência.
4. O imóvel da carteira passa a mostrar o aviso, e o status continua Disponível.
5. Se a coleta for interrompida no meio, nada é marcado.
6. Se o anúncio voltar ao ar, o aviso some sozinho.

O código está em `src/__tests__/demonstracao-saiu-da-origem.test.ts`.

Na tela de Imóveis, o imóvel afetado fica assim (imagem com dados de exemplo):

![Card de imóvel com o aviso "Saiu do site de origem. Confira se foi vendido."](images/aviso-saiu-da-origem.png)

Pontos para explicar:

- **Só uma leitura completa marca um anúncio como saído.** Teto de páginas atingido, página com erro ou fonte sem paginação não marcam nada, para não acusar um imóvel que só não foi lido.
- **O aviso não muda o status sozinho.** Um anúncio pode sair por ter sido pausado ou por mudança no site. Quem decide se foi vendido é o corretor.
- **Nada é apagado.** O anúncio recebe a data em `removed_at`; se reaparecer, a marca sai.

Detalhes técnicos em [Agregação de anúncios](Agregacao-de-anuncios).
