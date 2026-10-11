# Componentes Legados

Esta pagina separa compatibilidade historica da operacao atual. Um componente
estar presente no repositorio nao significa que ele deva ser usado com o
SQLite v4.

## Resumo

| Componente | Estado | Orientacao |
| --- | --- | --- |
| SQLite v3 e `SQLiteStorage` | Legado, somente compatibilidade | Nao usar em bancos novos |
| Proveniencia e baseline antigas | Legado | Nao executar sobre SQLite v4 |
| Supabase e pgloader | Legado e incompativel com v4 | Manter desativado |
| Migracao de backups antigos | Processo pontual concluido | Nao usar na rotina |
| Restauracao `.tar.gz` | Compatibilidade de leitura | Nao criar novos pacotes gzip |
| Modo sem `--collection-mode` | Compatibilidade funcional | Nao confundir com o schema legado |

## SQLite anterior ao v4

O modelo antigo usava, entre outros elementos:

```text
estados
ceasas
unidades
apresentacoes_unidade
cotacao_proveniencias
backfill_states
cotacoes.chave_identidade
cotacoes.chave_unica
```

O modelo atual substituiu essa organizacao por `fontes`, `apresentacoes`,
`controle_backfill` e pelo vinculo direto de cada cotacao a sua coleta. A
duplicidade documental agora e decidida por `fonte_id + SHA-256`.

`src/cotacoes_ceasa/storage/sqlite.py` continua disponivel para que snapshots
antigos sejam reconhecidos e lidos por rotas compativeis. Bancos vazios e novos
sao criados no esquema v4.

## Ferramentas de migracao antigas

Os arquivos abaixo pertencem ao ciclo anterior de proveniencia e baseline:

```text
scripts/preparar_proveniencia_sqlite.py
scripts/preparar_baseline_sqlite.py
src/cotacoes_ceasa/workflows/provenance.py
src/cotacoes_ceasa/workflows/deduplication.py
```

Eles nao sao a migracao do SQLite v4. O proprio codigo bloqueia as operacoes de
proveniencia e deduplicacao antiga quando detecta o esquema atual.

Os scripts `planejar_correcao_ceasa_df.py` e
`aplicar_correcao_ceasa_df.py` tambem sao manutencoes pontuais de snapshots
historicos, nao etapas da coleta normal.

## Supabase

A sincronizacao incremental, a substituicao completa e o `pgloader` dependem do
schema antigo. Consulte [Supabase](Supabase) para o estado e as condicoes de uma
eventual reimplementacao.

## Backups legados

O workflow `.github/workflows/migrar-backups-legados.yml` e os modulos de
migracao de backup foram criados para uma reorganizacao pontual do OneDrive.
Essa migracao ja foi concluida; a rotina atual usa `backups/staging`,
`backups/latest`, `backups/history/daily`, `backups/history/deep` e
`backups/audit`.

O restaurador ainda aceita `.tar.gz` para recuperar pacotes antigos. Novos
backups oficiais usam ZIP, TAR.XZ ou ZPAQ.

Os subcomandos `scripts/cotacoes.py compactar` e `descompactar` pertencem ao
empacotamento completo anterior. Para novos pacotes completos, use
`scripts/gerenciar_backups.py`; `compactar-banco` e `descompactar-banco`
continuam ativos para o asset SQLite da GitHub Release.

## Modo de coleta sem nome

O codigo chama de comportamento legado a execucao sem `--collection-mode`.
Nesse caso, `--target-date`, `--quotes-back` e historico incremental continuam
disponiveis. Esse modo funciona com SQLite v4 e nao deve ser confundido com o
schema legado do banco.
