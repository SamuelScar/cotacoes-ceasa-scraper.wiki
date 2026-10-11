# Pacotes e Backups

O OneDrive preserva a arvore completa `data/`. A GitHub Release publica apenas
o SQLite compactado e nao substitui um backup restauravel com raws.

## Estrutura gerenciada

```text
backups/
|-- staging/
|   `-- ceasa-data-AAAAMMDD-HHMMSS.zip
|-- latest/
|   `-- ceasa-data-latest.zip
|-- history/
|   |-- daily/
|   |   `-- ceasa-data-AAAAMMDD.tar.xz
|   `-- deep/
|       `-- ceasa-data-AAAAMMDD.zpaq
`-- audit/
    `-- backup-AAAAMMDD-HHMMSS.json
```

| Camada | Criada por | Formato | Retencao padrao |
| --- | --- | --- | ---: |
| `staging` | Cada coleta salva | ZIP Deflate nivel 1 | 2 dias apos consolidacao comprovada |
| `latest` | Cada coleta salva | O mesmo ZIP do staging | Somente o atual |
| `daily` | Consolidacao diaria | TAR + XZ nivel 3, multithread | 7 dias |
| `deep` | Consolidacao diaria | ZPAQ metodo 4, multithread | 30 dias |
| `audit` | Coleta e consolidacao | JSON | 365 dias |

Cada pacote e independente. O ZPAQ nao usa historico incremental entre dias.
Os nomes, algoritmos e niveis de compressao sao fixos no codigo.

## Fluxo imediato da coleta

`scripts/executar_backup_coleta.py` cria um unico ZIP depois da aprovacao do
gate de checkpoint. O mesmo arquivo validado e publicado atomicamente como:

```text
backups/staging/ceasa-data-AAAAMMDD-HHMMSS.zip
backups/latest/ceasa-data-latest.zip
```

O manifesto correspondente vai para `backups/audit/`. A etapa nao cria TAR.XZ
ou ZPAQ e nao executa retencao. Se staging falhar, `latest` nao e promovido.

## Consolidacao diaria

`.github/workflows/consolidar-backups-diarios.yml` chama
`scripts/consolidar_backups_diarios.py` uma vez por dia.

O processo:

1. lista stagings da data local;
2. escolhe o mais recente que possua manifesto valido;
3. confere caminho, tamanho, SHA-256, data e ID da execucao;
4. restaura a arvore em diretorio temporario;
5. valida camadas daily/deep que ja existam;
6. cria e publica somente as camadas ausentes;
7. publica um manifesto de consolidacao;
8. aplica retencao somente apos validar todas as camadas solicitadas;
9. torna elegiveis para limpeza apenas os stagings de datas consolidadas.

Executar o workflow novamente para a mesma data e seguro: camadas existentes
com prova valida sao reutilizadas.

## Garantias de publicacao

- O pacote e criado e validado localmente antes do upload.
- O SHA-256 e calculado sobre o artefato final.
- O upload usa nome temporario e so depois promove o nome definitivo.
- O tamanho remoto e conferido.
- O `latest` anterior possui rollback se a promocao falhar.
- A retencao exige prova de nova publicacao ou camada existente validada.
- Caminhos e nomes fora da politica gerenciada nao sao removidos.
- O manifesto e finalizado mesmo quando uma etapa falha.

## Configuracao

```env
DATA_MIGRATION_LOCKED=false
DATA_ONEDRIVE_BACKUP_ENABLED=true
DATA_ONEDRIVE_REMOTE=onedrive
DATA_ONEDRIVE_DIR=cotacoes-ceasa
DATA_ONEDRIVE_STAGING_RETENTION_DAYS=2
DATA_ONEDRIVE_DAILY_RETENTION_DAYS=7
DATA_ONEDRIVE_DEEP_RETENTION_DAYS=30
DATA_ONEDRIVE_AUDIT_RETENTION_DAYS=365
```

`RCLONE_CONFIG` deve ser um secret do environment `Crawler` contendo o
`rclone.conf` completo. Retencoes devem ser inteiros maiores ou iguais a `1`.

## Criar pacotes localmente

Prepare os diretorios:

```bash
mkdir -p .backup-work/manual/pacotes .backup-work/manual/resultados
BACKUP_DATE="$(TZ=America/Sao_Paulo date +%Y-%m-%d)"
```

ZIP `latest`:

```bash
docker compose run --rm \
  --user "$(id -u):$(id -g)" \
  --entrypoint python app \
  scripts/gerenciar_backups.py criar \
  --camada latest \
  --origem data \
  --saida /app/.backup-work/manual/pacotes \
  --resultado /app/.backup-work/manual/resultados/latest.json
```

TAR.XZ `daily`:

```bash
docker compose run --rm \
  --user "$(id -u):$(id -g)" \
  --entrypoint python app \
  scripts/gerenciar_backups.py criar \
  --camada daily \
  --data "$BACKUP_DATE" \
  --origem data \
  --saida /app/.backup-work/manual/pacotes \
  --resultado /app/.backup-work/manual/resultados/daily.json
```

ZPAQ `deep`:

```bash
docker compose run --rm \
  --user "$(id -u):$(id -g)" \
  --entrypoint python app \
  scripts/gerenciar_backups.py criar \
  --camada deep \
  --data "$BACKUP_DATE" \
  --origem data \
  --saida /app/.backup-work/manual/pacotes \
  --resultado /app/.backup-work/manual/resultados/deep.json
```

Esses comandos nao publicam no OneDrive. Os JSONs registram formato,
parametros, inventario, tamanho, reducao, duracao, SHA-256 e validacao.

## Publicacao manual

Prefira os workflows oficiais, pois eles criam o dossie, o manifesto e as
provas exigidas pela retencao. Para uma publicacao isolada, use
`scripts/gerenciar_backups.py publicar`; nunca use `rclone copy` diretamente no
nome definitivo.

Exemplo para um ZIP `latest` ja criado e validado:

```bash
docker compose run --rm \
  --user "$(id -u):$(id -g)" \
  -e RCLONE_CONFIG=/app/.backup-work/manual/rclone.conf \
  --entrypoint python app \
  scripts/gerenciar_backups.py publicar \
  --camada latest \
  --arquivo /app/.backup-work/manual/pacotes/ceasa-data-latest.zip \
  --destino backups/latest/ceasa-data-latest.zip \
  --execution-id publicacao-manual \
  --sha256 SEU_SHA256_DE_64_CARACTERES \
  --remote onedrive \
  --root cotacoes-ceasa \
  --resultado /app/.backup-work/manual/resultados/publicacao-latest.json
```

`scripts/executar_backups.py` ainda consegue criar `latest`, `daily` e `deep`
em uma unica execucao, mas nao e usado pelos workflows atuais. Ele deve ser
tratado como utilitario manual de compatibilidade, nao como descricao da
arquitetura de producao.

## Restauracao segura

O restaurador reconhece ZIP, TAR.XZ, ZPAQ e TAR.GZ legado. Ele:

- confere SHA-256 informado ou registrado em manifesto;
- rejeita caminhos absolutos, `..`, links e entradas especiais;
- extrai em diretorio temporario;
- exige `data/` e `data/cotacoes.sqlite`;
- executa `PRAGMA integrity_check`;
- troca a pasta apenas depois das validacoes;
- mantem rollback local durante a promocao.

Com SHA-256 conhecido:

```bash
docker compose run --rm \
  --user "$(id -u):$(id -g)" \
  --entrypoint python app \
  scripts/gerenciar_backups.py restaurar \
  --arquivo /app/.backup-work/manual/pacotes/ceasa-data-latest.zip \
  --raiz-projeto /app \
  --sha256 SEU_SHA256_DE_64_CARACTERES \
  --resultado /app/.backup-work/manual/resultados/restauracao.json
```

Com manifesto:

```bash
docker compose run --rm \
  --user "$(id -u):$(id -g)" \
  --entrypoint python app \
  scripts/gerenciar_backups.py restaurar \
  --arquivo /app/.backup-work/manual/pacotes/ceasa-data-latest.zip \
  --raiz-projeto /app \
  --manifesto /app/.backup-work/manual/backup-AAAAMMDD-HHMMSS.json \
  --resultado /app/.backup-work/manual/resultados/restauracao.json
```

So use o estado restaurado quando o JSON terminar com `status: completed`.

## Interpretar manifestos

| Campo | Significado |
| --- | --- |
| `document_type` | Coleta imediata, consolidacao ou outro fluxo |
| `execution_id` | Execucao produtora |
| `status` | Resultado geral |
| `source` | Inventario e tamanho da origem |
| `relationships.consolidation_source` | Staging usado na consolidacao, quando aplicavel |
| `layers.<nome>.package` | Formato, tamanho, duracao e SHA-256 |
| `layers.<nome>.validation` | Resultado da validacao local |
| `layers.<nome>.upload` | Temporario, destino e resultado remoto |
| `onedrive.quota_before/after` | Uso remoto antes e depois |
| `retention` | Plano, remocoes e erros |
| `runner` | Ambiente que produziu o pacote |
| `errors` | Falhas sanitizadas |

Uma camada restauravel deve ter pacote e upload concluidos, validacao aprovada e
SHA-256 valido.

## Retencao manual

`gerenciar_backups.py retencao` opera em simulacao por padrao. A aplicacao real
exige `--apply`, manifesto aberto e provas de camadas validas. Nao aplique uma
retencao manual sem revisar primeiro o JSON do dry-run.

## Backups legados

A migracao dos antigos diretorios `history/` e `latest/` da raiz ja foi
concluida. O workflow `.github/workflows/migrar-backups-legados.yml` e os
scripts correspondentes permanecem como registro e ferramenta pontual; nao
fazem parte da rotina.

Novos arquivos devem existir apenas nos cinco diretorios gerenciados. TAR.GZ e
aceito somente para restauracao de pacotes antigos.

## GitHub Release

`latest-data` contem somente `cotacoes.sqlite.xz`. Esse asset e adequado para
consulta e fallback do banco, mas nao permite reprocessar a historia porque nao
inclui raws.

## Paginas relacionadas

- [Fluxo do Crawler](Fluxo-do-Crawler)
- [Publicacao dos Dados](Publicacao-dos-Dados)
- [Diagnostico do Crawler](Diagnostico-do-Crawler)
- [Componentes Legados](Componentes-Legados)
