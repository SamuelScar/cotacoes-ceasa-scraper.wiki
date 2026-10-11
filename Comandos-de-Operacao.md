# Comandos de Operacao

Execute os comandos a partir da raiz do repositorio. A pasta `data/` nao e
versionada e permanece montada no container.

## Operacao normal

| Comando | Operacao |
| --- | --- |
| `docker compose run --rm baixar` | Baixa raws e registra coletas pendentes no SQLite v4 |
| `docker compose run --rm salvar` | Processa raws ativos e salva cotacoes |
| `docker compose run --rm tudo` | Baixa e processa somente os raws selecionados na rodada |
| `docker compose run --rm complementar-prohort` | Executa somente a complementacao PROHORT |
| `docker compose run --rm compactar-old` | Compacta HTMLs soltos de `old/` |

Os servicos de Supabase continuam no Compose, mas sao legados e incompativeis
com SQLite v4. Eles nao fazem parte da operacao normal.

Sem `--source`, a CLI percorre todas as fontes de `config/fontes.json`. Uma
falha de fonte nao interrompe automaticamente o lote das demais. Nos fluxos
`baixar` e `tudo`, `COTACOES_WORKERS` controla quantas fontes baixam em
paralelo; a gravacao no SQLite permanece sequencial.

## Executar uma fonte

```bash
# Baixar e extrair sem persistir
docker compose run --rm app --source ceasa-pe

# Baixar, extrair e salvar
docker compose run --rm app --source ceasa-pr --save

# Coletar uma data limite e mais 30 datas anteriores
docker compose run --rm app \
  --source ceasa-rj \
  --target-date 03/06/2026 \
  --quotes-back 30 \
  --save

# Listar categorias descobertas
docker compose run --rm app --source ceasa-pe --list-categories
```

| Modo isolado | Baixa raw | Extrai | Salva |
| --- | --- | --- | --- |
| `app --source <fonte>` | Sim | Sim | Nao |
| `app --source <fonte> --save` | Sim | Sim | Sim |
| `app --source <fonte> --process-raw` | Nao | Sim | Sim |

## Modos de coleta

### Atual

Usado na producao. Ignora a janela historica do `.env` e busca somente a
publicacao corrente:

```bash
docker compose run --rm app \
  --download-and-process \
  --collection-mode current
```

### Backfill controlado

Inclui apenas fontes com `backfill_enabled=true`:

```bash
docker compose run --rm app \
  --download-and-process \
  --collection-mode backfill \
  --quotes-back 100
```

Para remover deliberadamente o estado de uma fonte:

```bash
docker compose run --rm app \
  --source ceasa-pe \
  --reset-backfill-state
```

O cursor e salvo em `controle_backfill` no SQLite v4.

### Compatibilidade historica

Omitir `--collection-mode` mantem `--target-date`, `--quotes-back` e
`COTACOES_INCREMENTAL_HISTORY`. O codigo chama esse comportamento de legado,
mas ele nao seleciona o schema antigo do banco.

## Opcoes principais

| Opcao | Uso |
| --- | --- |
| `--source` | Limita a execucao a uma fonte |
| `--target-date` | Define a data limite |
| `--quotes-back` | Quantidade de datas anteriores ou `infinito` |
| `--collection-mode` | Seleciona `current` ou `backfill` |
| `--reset-backfill-state` | Remove o cursor da fonte indicada |
| `--list-categories` | Lista categorias descobertas |
| `--raw-dir` | Sobrescreve o diretorio de raws |
| `--pdf-text-cache-dir` | Sobrescreve o cache de texto dos PDFs |
| `--database-path` | Sobrescreve o caminho do SQLite |
| `--http-timeout-seconds` | Sobrescreve o timeout HTTP |
| `--request-delay-seconds` | Sobrescreve o intervalo entre requisicoes |
| `--workers` | Paralelismo entre fontes |
| `--force-reprocess` | Forca verificacao no legado; no v4 nao recria documentos processados |
| `--raw-detail-report` | Inclui uma linha por raw no relatorio detalhado |
| `--validate-checkpoint` | Executa o gate estrutural |
| `--validate-publication` | Executa o gate estrutural e as politicas por fonte |

Para consultar todas as opcoes:

```bash
docker compose run --rm app --help
```

## Paralelismo e pipeline

```bash
docker compose run --rm app --download-only --workers 3
docker compose run --rm app --download-and-process --workers 3
```

Cada fonte continua sequencial internamente. No fluxo `tudo`, uma fonte
concluida entra na fila de persistencia enquanto outras ainda baixam. Um unico
consumidor grava no SQLite.

Se uma fonte falhar depois de baixar parte dos raws, esses arquivos parciais
podem ser processados. Se a execucao for interrompida antes da persistencia,
use `docker compose run --rm salvar`.

## Raws e deduplicacao no v4

Arquivos ativos ficam em `data/raw/<fonte>/`. Versoes anteriores do mesmo grupo
podem ir para `old/`. `salvar` considera `.html` e `.pdf` diretamente na pasta
da fonte e ignora `old/` e ZIPs.

No SQLite v4:

- cada download cria ou conclui uma coleta;
- o SHA-256 usa os bytes exatos do arquivo;
- documentos repetidos sao identificados por fonte e hash;
- a copia redundante e removida quando o raw canonico existe;
- cotacoes iguais de documentos diferentes sao preservadas;
- repeticoes exatas dentro da mesma coleta sao descartadas.

`--force-reprocess` nao recria cotacoes de documentos ja processados no v4. A
CLI emite um aviso e continua ignorando esses documentos para nao duplicar o
historico.

## Reconstrucao em banco candidato

Nao apague o banco oficial para testar uma reconstrucao. Use outro caminho:

```bash
docker compose run --rm \
  -e COTACOES_DATABASE_PATH=data/cotacoes-candidata.sqlite \
  salvar
```

Esse comando cria um SQLite v4 novo e processa somente os raws ativos
disponiveis. `old/` e arquivos compactados nao sao incluidos automaticamente.
O CSV PROHORT tambem nao e reprocessado por `salvar`; execute o complemento
separadamente quando ele fizer parte da candidata. Uma reconstrucao historica
completa exige primeiro restaurar o pacote que contem todos os documentos
necessarios.

```bash
docker compose run --rm \
  -e COTACOES_DATABASE_PATH=data/cotacoes-candidata.sqlite \
  complementar-prohort
```

Antes de substituir qualquer banco, confira a candidata com a auditoria e
mantenha rollback do pacote anterior.

## Cache de PDF

Textos extraidos ficam em `data/cache/pdf-text/`. O cache e indexado pelo hash
do PDF e pela versao da estrategia de extracao. Apaga-lo nao remove raws nem
cotacoes; apenas forca nova extracao.

## PROHORT

Para executar automaticamente depois dos fluxos que salvam:

```env
COTACOES_COMPLEMENT_PROHORT=true
```

Para executar sob demanda:

```bash
docker compose run --rm complementar-prohort
```

No v4, o CSV e preservado como raw de uma coleta `prohort`. O complemento nao
sobrescreve `preco_comum` preenchido e registra alteracoes em
`cotacao_complementos`.

## Gates

```bash
docker compose run --rm app \
  --validate-checkpoint \
  --health-report-path data/logs/execucao/<id>/etapas/saude.json \
  --publication-gate-report-path data/logs/execucao/<id>/etapas/gate-checkpoint.json
```

```bash
docker compose run --rm app \
  --validate-publication \
  --health-report-path data/logs/execucao/<id>/etapas/saude.json \
  --publication-gate-report-path data/logs/execucao/<id>/etapas/gate-publicacao.json
```

## Auditoria integral

```bash
docker compose run --rm \
  --user "$(id -u):$(id -g)" \
  --entrypoint python app \
  auditar_banco.py \
  --verify-raw \
  --full-integrity-check
```

Acrescente `--fail-on-error-findings` quando a automacao precisar retornar
codigo `2` diante de achados classificados como erro.

## Compactar e restaurar o SQLite publico

```bash
docker compose run --rm \
  --user "$(id -u):$(id -g)" \
  --entrypoint python app \
  scripts/cotacoes.py compactar-banco \
  --arquivo cotacoes.sqlite.xz
```

```bash
docker compose run --rm \
  --user "$(id -u):$(id -g)" \
  --entrypoint python app \
  scripts/cotacoes.py descompactar-banco \
  --arquivo cotacoes.sqlite.xz
```

Os comandos validam o SQLite e fazem a substituicao de forma controlada.

## Backups completos

Criacao local de um ZIP `latest`, sem publicacao remota:

```bash
mkdir -p .backup-work/manual/pacotes .backup-work/manual/resultados

docker compose run --rm \
  --user "$(id -u):$(id -g)" \
  --entrypoint python app \
  scripts/gerenciar_backups.py criar \
  --camada latest \
  --origem data \
  --saida /app/.backup-work/manual/pacotes \
  --resultado /app/.backup-work/manual/resultados/latest.json
```

O workflow de coleta usa `scripts/executar_backup_coleta.py` para publicar
`staging` e `latest`. O workflow diario usa
`scripts/consolidar_backups_diarios.py` para criar `daily` e `deep`. Consulte
[Pacotes e Backups](Pacotes-e-Backups) antes de publicar ou restaurar
manualmente.

## Logs

Cada comando gerenciado cria um dossie em `data/logs/execucao/<id>/` com
`resumo.md`, `resultado.json`, `execucao.json`, `console.log` e relatorios em
`etapas/`. `_INCOMPLETA` indica que a consolidacao do diagnostico ainda nao foi
concluida com seguranca.

## Comandos legados

Nao use com SQLite v4:

```text
docker compose run --rm sincronizar-supabase
docker compose run --rm substituir-supabase
docker compose run --rm migrar-supabase-pgloader
scripts/preparar_proveniencia_sqlite.py
scripts/preparar_baseline_sqlite.py
```

Consulte [Componentes Legados](Componentes-Legados).
