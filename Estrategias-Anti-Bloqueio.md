# Estrategias Anti Bloqueio

O scraper reduz requisicoes desnecessarias e interrompe a coleta quando uma
fonte recusa o acesso. Ele nao tenta contornar bloqueios.

## Comportamento implementado

- Intervalo minimo configurado por `COTACOES_REQUEST_DELAY_SECONDS`.
- Jitter de ate 0,5 segundo entre requisicoes.
- Cache limitado de respostas GET e POST durante a execucao.
- Sessao e cookies preservados durante a execucao.
- Ate quatro tentativas com backoff exponencial para `408`, `429`, `500`,
  `502`, `503`, `504` e falhas temporarias de conexao.
- Respeito ao cabecalho `Retry-After`.
- Interrupcao imediata em HTTP 403.
- Tratamento de HTTP 404 e 410 como recurso historico ausente, sem retries.
- Interrupcao em HTTP 429 persistente.
- Interrupcao da fonte em falhas HTTP ou de conexao persistentes.
- `COTACOES_WORKERS` paraleliza apenas fontes diferentes; cada fonte preserva
  seu proprio intervalo e sua propria sessao.

O cache em memoria nao continua entre execucoes. Para reutilizar raws ativos,
configure:

```env
COTACOES_REUSE_RAW_BEFORE_REQUEST=true
```

## Coletas longas

Baixe primeiro e processe depois quando quiser preservar o progresso:

```bash
docker compose run --rm baixar
docker compose run --rm salvar
```

Cada raw encontrado e salvo durante o download. Se uma fonte falhar, as demais
continuam no fluxo de todas as fontes.

Se `tudo` for interrompido e houver raws preservados que ainda nao foram
processados, execute `salvar`. No SQLite v4, as coletas pendentes sao
reassociadas aos raws correspondentes durante essa retomada.

Com `COTACOES_INCREMENTAL_HISTORY=true`, uma nova execucao historica continua
antes do raw ativo mais antigo e evita solicitar novamente toda a janela mais
recente. `COTACOES_REUSE_RAW_BEFORE_REQUEST` continua reservado para reutilizar
datas que forem solicitadas novamente.

O workflow de producao usa `--collection-mode current`, que desativa a janela
historica mesmo que o `.env` possua outro valor. Para uma expansao historica
controlada, use `--collection-mode backfill`; somente fontes habilitadas em
`config/fontes.json` participam e o cursor persistido evita repetir rodadas sem
progresso antes da proxima rechecagem.

## Praticas nao adotadas

O projeto nao usa rotacao de IP, proxies, troca de fingerprint, rotacao de
User-Agent ou limpeza de cookies para contornar recusas da fonte. Ao receber um
bloqueio, reduza a janela ou o ritmo e retome depois.
