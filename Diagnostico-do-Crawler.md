# Diagnostico do Crawler

Use sempre o dossie da propria rodada. Arquivos antigos em
`data/relatorios/` podem ser consultados como historico, mas nao representam a
estrutura atual dos workflows.

## Onde olhar primeiro

1. Em **Actions**, abra o workflow e identifique `Run ID` e `Run attempt`.
2. Leia o Step Summary do job.
3. Baixe o artifact de diagnostico da mesma execucao.
4. Abra `resumo.md` e depois `resultado.json`.
5. Consulte `execucao.json` para status final, codigo de saida,
   `retention_safe` e `final_error`.
6. Use os arquivos de `etapas/` para localizar a decisao que bloqueou a rodada.

## Dossie da coleta

| Arquivo | Conteudo |
| --- | --- |
| `resumo.md` | Visao consolidada usada no job e no e-mail |
| `resultado.json` | Restauracao, scraper, gates e publicacoes em formato estruturado |
| `execucao.json` | Ciclo de vida, etapa, saida e seguranca para retencao |
| `console.log` | Saida combinada do scraper e dos gates |
| `etapas/scraper.md` | Configuracao sanitizada, metricas e fontes |
| `etapas/scraper.relatorio.json` | Resultado estruturado produzido pela CLI |
| `etapas/saude.json` | Baseline, delta, atualidade e falhas por fonte |
| `etapas/gate-checkpoint.json` | Integridade e regressao do estado salvavel |
| `etapas/gate-publicacao.json` | Decisao sobre a GitHub Release |
| `etapas/backup-coleta.json` | Staging, latest, manifesto e quota |
| `etapas/publicacao.json` | Resultado final das publicacoes |

`_INCOMPLETA` significa que o dossie ainda esta em andamento ou nao foi
finalizado com seguranca. Uma operacao pode ter `status: failed` e
`complete: true`: a tarefa falhou, mas o diagnostico foi consolidado.

## Outros workflows

- A consolidacao diaria grava `etapas/consolidacao-diaria.json` e
  `etapas/consolidacao-diaria-layers.json`.
- Os manifestos gerados dentro do dossie usam `etapas/backup-*.json`.
- A auditoria semanal grava em `data/logs/auditoria/<id>/` e publica esse
  diretorio como artifact por 90 dias.
- Os artifacts da coleta e da consolidacao ficam por 30 dias.

## Interpretar os gates

- Checkpoint reprovado: nenhum novo backup ou SQLite deve substituir o estado
  valido anterior.
- Checkpoint aprovado e gate por fonte reprovado: o OneDrive pode receber
  staging/latest, mas a release permanece inalterada.
- Gate de publicacao aprovado: o SQLite pode substituir o asset da release.
- `decision: bypassed`: houve confirmacao manual no `workflow_dispatch`; a
  excecao deve aparecer no resumo.

O gate estrutural confere banco presente e nao vazio, `PRAGMA quick_check`,
chaves estrangeiras, relatorio de saude e regressao de contagem, ID ou data. O
gate por fonte aplica `publication_policy` de `config/fontes.json`.

## Restauracao

| Origem | Conteudo | Uso |
| --- | --- | --- |
| OneDrive `latest` | Toda a arvore `data/` | Continuidade e auditoria |
| GitHub Release | Apenas `cotacoes.sqlite.xz` | Fallback e consumo |

A restauracao OneDrive deve validar pacote, manifesto e SHA-256. Se ela falhar,
o workflow tenta a release. Se nenhuma origem for valida, o scraper nao roda.

Falhas de permissao como `Permission denied` em `console.log`, no SQLite ou em
`data/` indicam que algum arquivo foi criado com usuario diferente do runner.
As etapas oficiais executam Docker com o UID/GID do host; confira se um comando
manual antigo nao deixou arquivos de `root`.

## Diagnosticar a coleta v4

Observe em `coletas`:

- `pendente` remanescente: interrupcao antes da consolidacao;
- `erro_download`: falha antes de preservar o raw;
- `erro_processamento`: parsing, validacao ou persistencia falhou;
- `descartada_duplicada`: documento repetido corretamente relacionado;
- `processada`: documento canonico concluido.

Uma coleta duplicada deve apontar para outra coleta da mesma fonte e SHA-256.
Ela nao deve possuir caminho de raw proprio. Cotacoes devem apontar apenas para
coletas `processada`.

## Auditoria integral

O entrypoint detecta automaticamente o schema. No v4 ele valida:

- tabelas, colunas, indices, `user_version` e chaves estrangeiras;
- consistencia entre status e campos de `coletas`;
- SHA-256 e unicidade do documento canonico por fonte/hash;
- referencias das tentativas duplicadas;
- cotacoes fora de coletas processadas;
- repeticoes exatas dentro da mesma coleta;
- datas, precos e cadastros obrigatorios;
- complementos PROHORT e controle de backfill;
- cobertura por fonte e lacunas temporais;
- raws diretos, em `old/` ou dentro de ZIPs, quando `--verify-raw` e usado;
- estabilidade do banco durante a leitura.

Cotacoes iguais em documentos diferentes nao sao erro.

Execucao local completa:

```bash
docker compose run --rm \
  --user "$(id -u):$(id -g)" \
  --entrypoint python app \
  auditar_banco.py \
  --verify-raw \
  --full-integrity-check \
  --fail-on-error-findings
```

Codigos esperados:

- `0`: auditoria concluida sem falha operacional; alertas podem existir;
- `1`: auditoria nao conseguiu concluir;
- `2`: concluiu, mas encontrou erros e `--fail-on-error-findings` foi usado.

O diretorio passado em `--output` deve ser novo. Nao o crie antecipadamente.

## Sinais que exigem investigacao

- checkpoint reprovado;
- release preservada por uma fonte obrigatoria;
- coletas pendentes em pacote publicado;
- mais de um raw canonico para a mesma fonte e SHA-256;
- raw ausente ou hash divergente;
- cotacao vinculada a coleta com erro ou duplicada;
- repeticao exata dentro da mesma coleta;
- complemento PROHORT inconsistente;
- staging publicado sem manifesto correspondente;
- consolidacao sem candidato valido;
- falha de `tee` ao gravar `console.log`;
- `_INCOMPLETA` depois do fim da execucao.

## Comandos locais

Reprocessar raws ativos ainda nao concluidos:

```bash
docker compose run --rm salvar
```

Validar um checkpoint existente:

```bash
docker compose run --rm app \
  --validate-checkpoint \
  --health-report-path data/logs/execucao/<id>/etapas/saude.json \
  --publication-gate-report-path data/logs/execucao/<id>/etapas/gate-checkpoint.json
```

No SQLite v4, `--force-reprocess` nao recria cotacoes de documentos ja
processados. Para comparar um reprocessamento completo, use um banco candidato
novo e preserve o original.
