# Escopo e mudanças em relação à RFC

A RFC do projeto ("Imovelink: Sistema Web para Gestão de Imóveis e Auxílio na Prospecção de Leads no Setor Imobiliário") descreveu o produto antes do desenvolvimento. Esta página compara o que foi proposto com o que está em produção e registra o motivo de cada diferença.

> Esta página descreve o código. Ela não substitui a validação do escopo pelo orientador, que deve ser registrada à parte.

## Os três pilares da proposta

| Pilar | Proposto | Entregue |
| --- | --- | --- |
| Gerenciamento centralizado de imóveis | Cadastro e manutenção do portfólio da imobiliária | Cadastro, listagem, alteração de preço e status, exclusão por papel e histórico de alterações (RF01–RF03) |
| Busca otimizada de imóveis | Busca em linguagem natural interpretada por IA | Busca por descrição interpretada pelo Google Gemini, com filtros e ordenação no servidor e modo local por regras quando a IA não está disponível (RF04) |
| Prospecção de leads com IA | Captação, qualificação e acompanhamento em Kanban | Captação pela vitrine, pontuação do contato, quadro por etapas com mudança de etapa e sugestão de imóveis pela busca (RF06 e RF10) |

## Entregue como proposto

- **Aplicação web para corretores**, com papéis de corretor e gestor e permissões por papel.
- **Frontend em Next.js 15 (App Router), React 19 e TypeScript**, com Tailwind CSS, TanStack Query e Zustand.
- **PostgreSQL** como banco relacional.
- **Multi-tenant:** cada imobiliária enxerga apenas os próprios imóveis, contatos e usuários.
- **Vitrine pública por imobiliária (white-label)**, com identidade visual própria (cores, logotipo, contato), renderizada no servidor (SSR) e com microdados Schema.org. Cada vitrine tem seu endereço em `/vitrine/[slug]`, sob o domínio do Imovelink.
- **Kanban de leads acoplado à busca:** o quadro de contatos usa a busca por descrição para sugerir imóveis a cada contato.
- **Arquitetura em serviços e repositórios** (Service-Repository), documentada no [modelo C4](Diagramas-C4).
- **Testes automatizados com portão de cobertura, CI/CD e deploy em nuvem** (veja [Deploy](Deploy)).

## Mudanças de tecnologia

| Proposto | Entregue | Motivo |
| --- | --- | --- |
| Backend em Laravel 11 (PHP), API REST separada do frontend | Route Handlers do Next.js, no mesmo projeto do frontend | Um único desenvolvedor: um projeto, uma linguagem (TypeScript de ponta a ponta), um pipeline e um deploy. Os tipos de domínio são compartilhados entre servidor e interface |
| Autenticação com Laravel Sanctum e RBAC com Spatie | Autenticação própria: senhas com scrypt, sessões revogáveis no PostgreSQL, permissões em `rbac.ts` | Consequência da troca de backend. Detalhes em [Autenticação e autorização](Autenticacao-e-autorizacao) |
| LLM DeepSeek ou OpenAI | Google Gemini | Disponibilidade de camada gratuita e saída estruturada validada por schema. O cliente de IA fica isolado em um módulo, então trocar de provedor não afeta as regras |
| Busca vetorial com pgvector e embeddings | A IA extrai critérios estruturados do texto; filtro e ordenação são feitos no servidor | Resultados explicáveis (cada imóvel mostra por que foi selecionado) e funcionamento garantido sem a IA, pelo modo local por regras |
| Geocodificação e distância com PostGIS | Coordenadas aproximadas por bairro e distância pela fórmula de Haversine | O catálogo é de uma única cidade; a precisão por bairro atende à busca "perto de" sem depender de extensão do banco nem de serviço de geocodificação |
| Componentes Shadcn/UI | Componentes próprios sobre Radix UI e Tailwind CSS | Poucos componentes necessários; Radix é a mesma base de acessibilidade usada pelo Shadcn |

## Itens da proposta não entregues

| Item | Situação |
| --- | --- |
| Assinaturas recorrentes pela API do Asaas | Não implementado. É o principal item da proposta que ficou de fora: aparece na tabela comparativa (integração bancária) e no cronograma (Sprint 5). A cobrança das imobiliárias não altera os fluxos do corretor, que são o foco do trabalho, e foi deixada para depois da entrega acadêmica |
| Armazenamento de arquivos em S3 | Não implementado. As fotos dos imóveis são referenciadas por endereço (URL); como o sistema não recebe envio de arquivos, não precisou de armazenamento próprio |
| Qualificação de leads por modelo preditivo | Parcial. A IA (Google Gemini) extrai os critérios do pedido do contato; a pontuação é calculada por regras sobre esses critérios (orçamento, bairro, compatibilidade com o estoque e urgência). Não há um modelo treinado com histórico de vendas |

## Itens entregues além da proposta

- **Agregação de anúncios de outros sites (RF09):** indexa anúncios respeitando o `robots.txt`, guarda apenas dados factuais e o link de origem. Veja [Agregação de anúncios](Agregacao-de-anuncios).
- **Histórico de alterações dos imóveis (RF03):** responsável, data e valores anteriores e novos.
- **Monitoramento:** métricas para o Prometheus e regras de alerta. Veja [Monitoramento](Monitoramento).
- **Análise estática** com SonarCloud no pipeline.

## Validação com usuários

A RFC prevê validar a solução com corretores, medindo o tempo de busca e o controle de oportunidades. Esse resultado depende da validação com o parceiro e é registrado fora deste repositório.
