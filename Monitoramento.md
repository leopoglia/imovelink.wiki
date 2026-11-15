# Monitoramento

A aplicação expõe métricas no formato do Prometheus e traz a configuração de coleta e as regras de alerta versionadas em `monitoring/`.

## Como rodar

```bash
npm run dev       # aplicação (3000) + Prometheus (9090); Ctrl+C encerra os dois
npm run dev:app   # só a aplicação
npm run monitor   # só o Prometheus
```

O executável do Prometheus **não** está no repositório. Baixe em [prometheus.io/download](https://prometheus.io/download) (windows-amd64) e descompacte; o script procura em `Downloads`, `LocalAppData\Programs` e `C:\prometheus`. Para outro caminho:

```powershell
$env:PROMETHEUS_BIN = "D:\ferramentas\prometheus\prometheus.exe"
```

O painel fica em `http://localhost:9090`: `/targets` mostra a coleta e `/alerts` as regras.

## O que é medido

O endpoint `/api/metrics` expõe três camadas.

| Camada | Métricas |
| --- | --- |
| Runtime do Node | memória, CPU, atraso do event loop, coleta de lixo |
| Infraestrutura | `imovelink_banco_disponivel` — 1 ou 0, medido com prazo de 2s |
| Aplicação | `imovelink_http_requisicoes_total` e `imovelink_http_duracao_segundos`, por rota, método e status |
| Negócio | `imovelink_anuncios_externos` por fonte, `imovelink_coletas_total` por resultado |

As métricas de negócio são o que diferencia este monitoramento de um painel genérico: elas respondem "o acervo agregado está crescendo?" e "as coletas estão falhando?", não apenas "o servidor está de pé?".

## Duas decisões de projeto

**O nome da rota é escrito no código, não extraído da URL.** Se viesse da URL, `/api/properties/abc` e `/api/properties/def` virariam séries diferentes e a base cresceria sem limite — o problema de cardinalidade. Por isso todas as chamadas a um imóvel caem em `/api/properties/[id]`.

**O `/api/metrics` não é instrumentado.** O Prometheus o consulta a cada 15 segundos; contá-lo encheria os dados com a própria coleta.

## Consultas úteis

```promql
sum(rate(imovelink_http_requisicoes_total[5m])) * 60    # requisições por minuto
sum by (status) (imovelink_http_requisicoes_total)      # distribuição de status
imovelink_anuncios_externos                             # acervo por fonte
imovelink_process_resident_memory_bytes / 1024 / 1024   # memória em MB

histogram_quantile(                                     # tempo no percentil 95
  0.95,
  sum(rate(imovelink_http_duracao_segundos_bucket[5m])) by (le, rota)
)
```

## Alertas

Cinco regras em `monitoring/alertas.yml`: aplicação fora do ar, banco indisponível, mais de 5% de respostas 5xx, percentil 95 acima de 3 segundos e event loop travado.

**Limitação conhecida:** as regras são avaliadas e aparecem como `firing` na interface, mas não notificam ninguém. Enviar e-mail ou mensagem exigiria o Alertmanager, um componente separado que ainda não foi configurado.

## Acesso

O endpoint `/api/metrics` não exige sessão, porque o Prometheus raspa sem credencial. Ele expõe apenas contadores agregados — nenhum dado de imóvel, cliente ou usuário. Numa publicação real esse caminho ficaria restrito à rede interna.
