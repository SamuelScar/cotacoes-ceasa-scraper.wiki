# Ambiente e Configuracao

## Requisitos

- Docker;
- Docker Compose.

A imagem usa Python 3.12 e instala as dependencias do `pyproject.toml`. Tambem
inclui 7-Zip, XZ, ZPAQ, `rclone`, `pigz`, `qpdf` e ferramentas de PDF usadas por
coleta, auditoria e backups. Os horarios operacionais usam
`America/Sao_Paulo`.

## Preparacao local

```bash
cp .env.example .env
docker compose build
```

O Compose monta o repositorio em `/app`. A pasta `data/` permanece no host e
nao e versionada. Bancos novos sao inicializados no SQLite v4; um banco antigo
e detectado como legado e nao e convertido implicitamente.

## Variaveis locais

Argumentos da CLI sobrescrevem os valores equivalentes do `.env`.

| Variavel | Padrao | Uso |
| --- | --- | --- |
| `COTACOES_SOURCES_FILE` | `config/fontes.json` | Cadastro das fontes |
| `COTACOES_RAW_DIR` | `data/raw` | Raws HTML, PDF e PROHORT |
| `COTACOES_PDF_TEXT_CACHE_DIR` | `data/cache/pdf-text` | Cache da extracao de PDFs |
| `COTACOES_DATABASE_PATH` | `data/cotacoes.sqlite` | Banco SQLite |
| `COTACOES_HTTP_TIMEOUT_SECONDS` | `30` | Timeout por requisicao |
| `COTACOES_REQUEST_DELAY_SECONDS` | `2.0` | Intervalo minimo por fonte |
| `COTACOES_WORKERS` | `1` | Fontes baixadas em paralelo |
| `COTACOES_REUSE_RAW_BEFORE_REQUEST` | `false` | Reutiliza raw ativo antes da requisicao |
| `COTACOES_TARGET_DATE` | vazio | Data limite em `DD/MM/YYYY` ou `YYYY-MM-DD` |
| `COTACOES_QUOTES_BACK` | `0` | Datas anteriores ou `infinito` |
| `COTACOES_INCREMENTAL_HISTORY` | `true` no exemplo | Continua antes do historico local |
| `COTACOES_COMPLEMENT_PROHORT` | `false` | Executa PROHORT depois da persistencia |
| `COTACOES_EXECUTION_RETENTION_DAYS` | `30` | Idade maxima dos dossies concluidos |
| `COTACOES_EXECUTION_RETENTION_COUNT` | `120` | Quantidade maxima de dossies concluidos |

`COTACOES_SUPABASE_DATABASE_URL` e `COTACOES_SUPABASE_BATCH_SIZE` permanecem
no exemplo apenas para o codigo legado. Elas nao sao necessarias para o SQLite
v4 nem para os workflows atuais.

Exemplos de janela historica no modo sem `--collection-mode`:

```env
# Somente a publicacao atual
COTACOES_TARGET_DATE=
COTACOES_QUOTES_BACK=0

# Data limite e mais 30 datas encontradas
COTACOES_TARGET_DATE=29/05/2026
COTACOES_QUOTES_BACK=30

# Todo o historico encontrado
COTACOES_TARGET_DATE=
COTACOES_QUOTES_BACK=infinito
```

`quotes_back` conta datas de cotacao, nao dias corridos. O modo infinito para
depois de 366 tentativas consecutivas sem encontrar data anterior. Fontes com
historico limitado aplicam seus proprios limites.

## Modos de coleta

- `--collection-mode current`: forca data vazia, `quotes_back=0` e historico
  incremental desligado. E o modo da producao.
- `--collection-mode backfill`: exige janela maior que zero, rejeita data
  limite manual e inclui somente fontes com `backfill_enabled=true`.
- sem `--collection-mode`: mantem os controles historicos do `.env`. O codigo
  chama esse comportamento de legado, mas ele funciona com SQLite v4.

Com `COTACOES_INCREMENTAL_HISTORY=true`, uma busca historica comeca antes do raw
ativo mais antigo; se ele nao existir, usa a data mais antiga do banco. Uma data
limite manual tem prioridade. Com `quotes_back=0`, o incremental fica inativo.

`COTACOES_REUSE_RAW_BEFORE_REQUEST=true` procura apenas em
`data/raw/<fonte>/`; nao consulta `old/` nem ZIPs.

## Environment `Crawler`

Os workflows leem variables e secrets em **Settings > Environments > Crawler**.
O disparo manual usa a mesma configuracao. `bypass_publication_gate` e um input
do `workflow_dispatch`, nao uma variavel persistente.

| Variable | Padrao | Uso |
| --- | --- | --- |
| `DATA_MIGRATION_LOCKED` | `false` | Bloqueia coleta, consolidacao e auditoria |
| `DATA_RELEASE_TAG` | `latest-data` | Tag fixa do SQLite publico |
| `DATA_ASSET_NAME` | `cotacoes.sqlite.xz` | Asset da release; deve terminar em `.xz` |
| `DATA_ONEDRIVE_BACKUP_ENABLED` | `false` | Habilita continuidade completa no OneDrive |
| `DATA_ONEDRIVE_REMOTE` | `onedrive` | Nome do remote `rclone` |
| `DATA_ONEDRIVE_DIR` | `cotacoes-ceasa` | Raiz remota gerenciada |
| `DATA_ONEDRIVE_STAGING_RETENTION_DAYS` | `2` | Retencao de staging consolidado |
| `DATA_ONEDRIVE_DAILY_RETENTION_DAYS` | `7` | Retencao dos TAR.XZ diarios |
| `DATA_ONEDRIVE_DEEP_RETENTION_DAYS` | `30` | Retencao dos ZPAQ profundos |
| `DATA_ONEDRIVE_AUDIT_RETENTION_DAYS` | `365` | Retencao de manifestos |
| `COTACOES_WORKERS` | `1` | Fontes paralelas na coleta |
| `COTACOES_REQUEST_DELAY_SECONDS` | `7.0` | Delay usado no runner |
| `COTACOES_COMPLEMENT_PROHORT` | `false` | Complemento automatico |
| `COTACOES_SEND_REPORT_EMAIL` | `true` | Solicita envio quando SMTP existe |
| `COTACOES_EXECUTION_RETENTION_DAYS` | `30` | Retencao local por idade |
| `COTACOES_EXECUTION_RETENTION_COUNT` | `120` | Retencao local por quantidade |

O workflow ainda prepara `COTACOES_TARGET_DATE`, `COTACOES_QUOTES_BACK` e
`COTACOES_INCREMENTAL_HISTORY`, mas `current` substitui esses valores durante a
coleta automatica.

## Secrets

| Secret | Obrigatorio quando | Uso |
| --- | --- | --- |
| `RCLONE_CONFIG` | OneDrive ou auditoria semanal | Conteudo completo do `rclone.conf` |
| `SMTP_HOST` | Envio de e-mail | Servidor SMTP |
| `SMTP_PORT` | Envio de e-mail | Porta SMTP |
| `SMTP_USER` | Envio autenticado | Usuario SMTP |
| `SMTP_PASSWORD` | Envio autenticado | Senha SMTP |
| `REPORT_EMAIL_FROM` | Envio de e-mail | Remetente |
| `REPORT_EMAIL_TO` | Envio de e-mail | Destinatario |

Para gerar o `RCLONE_CONFIG`:

```bash
rclone config
rclone config file
```

O remote precisa ter o nome indicado em `DATA_ONEDRIVE_REMOTE`. O workflow
grava o secret em diretorio temporario, fora do Git e do contexto persistente.

## Diretorios remotos gerenciados

Dentro de `DATA_ONEDRIVE_DIR`, somente estes caminhos pertencem a automacao:

```text
backups/staging/
backups/latest/
backups/history/daily/
backups/history/deep/
backups/audit/
```

Se OneDrive estiver desabilitado ou sem secret no workflow de coleta, o crawler
usa o SQLite da GitHub Release como fallback. A consolidacao diaria, por outro
lado, e pulada quando OneDrive esta desabilitado.

## Agendamentos

| Workflow | Agenda UTC | Finalidade |
| --- | --- | --- |
| `scraper-release.yml` | `03:17`, `09:17`, `15:17`, `21:17` diariamente | Coleta, staging/latest e release |
| `consolidar-backups-diarios.yml` | `01:30` diariamente | Daily/deep e retencao |
| `auditoria-semanal.yml` | domingo `06:47` | Auditoria integral do pacote completo |

## Logs locais

Os dossies ficam em `data/logs/execucao/`. A retencao remove somente diretorios
sem `_INCOMPLETA`, com `execucao.json` valido e `retention_safe=true`. Valores
de retencao invalidos interrompem a limpeza sem remover arquivos.
