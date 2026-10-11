# Fluxo do Crawler

O crawler de producao roda pelo workflow
`.github/workflows/scraper-release.yml`. Ele aceita disparo manual e possui
quatro agendamentos diarios em UTC: `03:17`, `09:17`, `15:17` e `21:17`.

Todos os workflows operacionais usam o mesmo grupo de concorrencia,
`latest-data-release`, sem cancelamento em andamento. Assim, coleta,
consolidacao, auditoria e migracoes nao alteram os mesmos artefatos ao mesmo
tempo.

## Bloqueio de manutencao

`DATA_MIGRATION_LOCKED=true` impede coleta, consolidacao diaria e auditoria
antes de checkout, download ou processamento. A variavel deve ser ativada e
desativada manualmente no environment `Crawler`.

## Coleta e publicacao imediata

1. Cria um ID e um dossie exclusivo em `data/logs/execucao/`.
2. Resolve as variaveis do environment `Crawler`, gera um `.env` temporario e
   constroi a imagem Docker.
3. Ativa o OneDrive somente quando `DATA_ONEDRIVE_BACKUP_ENABLED=true` e o
   secret `RCLONE_CONFIG` existe.
4. Tenta restaurar `backups/latest/ceasa-data-latest.zip` com manifesto e
   SHA-256. Se isso falhar, tenta restaurar `cotacoes.sqlite.xz` da release
   `latest-data`.
5. Encerra antes do scraper quando nenhum estado anterior valido foi
   restaurado.
6. Executa `--download-and-process --collection-mode current` com o UID e GID
   do runner. O modo `current` busca apenas a publicacao atual.
7. Registra downloads e processamento no ciclo de vida de `coletas`, aplica a
   deduplicacao documental e salva as cotacoes no SQLite v4.
8. Gera `etapas/saude.json` com baseline, resultado por fonte, datas e delta da
   rodada.
9. Executa o gate estrutural do checkpoint.
10. Executa separadamente o gate de publicacao por fonte.
11. Com o checkpoint aprovado e OneDrive ativo, cria um unico ZIP completo e o
    publica em dois destinos: um staging datado e o `latest` fixo. Publica
    tambem o manifesto em `backups/audit/`. Nao cria `daily` ou `deep` nessa
    rodada e nao aplica retencao.
12. Com o gate de publicacao aprovado, compacta somente o SQLite e substitui
    `cotacoes.sqlite.xz` na release fixa.
13. Confirma que ao menos um destino externo recebeu o estado valido, finaliza
    o dossie, tenta enviar e-mail e publica os diagnosticos como artifact.

O Docker e executado com `--user "$(id -u):$(id -g)"` nas etapas que escrevem
arquivos restaurados, banco ou logs. Isso evita que uma etapa posterior perca
acesso por arquivos pertencentes a `root`.

## Gates e destinos

| Decisao | OneDrive | GitHub Release |
| --- | --- | --- |
| Checkpoint reprovado | Nao publica | Nao publica |
| Checkpoint aprovado e gate por fonte reprovado | Publica staging/latest, quando ativo | Preserva a release anterior |
| Ambos aprovados | Publica staging/latest | Atualiza `cotacoes.sqlite.xz` |
| Bypass manual do gate por fonte | Publica normalmente | Atualiza a release e registra a excecao |

O bypass existe somente em `workflow_dispatch`. Ele nao ignora o gate
estrutural do checkpoint.

## Consolidacao diaria

O workflow `.github/workflows/consolidar-backups-diarios.yml` roda diariamente
as `01:30 UTC` (`22:30` do dia anterior em Sao Paulo) e tambem aceita disparo
manual.

1. Exige OneDrive habilitado, `RCLONE_CONFIG` e migracao desbloqueada.
2. Lista os stagings da data local de consolidacao.
3. Escolhe o staging valido mais recente, exigindo manifesto e SHA-256
   compativeis.
4. Restaura o pacote em uma area temporaria.
5. Valida se `daily` e `deep` da data ja existem e estao comprovados por
   manifesto.
6. Cria somente as camadas ausentes: TAR.XZ diario e ZPAQ profundo.
7. Publica um manifesto de consolidacao.
8. Aplica retencao depois que todas as camadas solicitadas estiverem validas.
9. Remove stagings antigos somente para datas cuja consolidacao foi comprovada.

O processo e idempotente: uma camada valida ja existente e reutilizada, sem
criar outra copia da mesma data.

## Coleta atual e backfill

O workflow de publicacao usa sempre `current`. O historico controlado e uma
operacao separada:

```bash
docker compose run --rm app \
  --download-and-process \
  --collection-mode backfill \
  --quotes-back 100
```

Somente fontes com `backfill_enabled=true` participam. O cursor fica em
`controle_backfill`; quando uma rodada nao encontra data mais antiga, a fonte e
adiada para rechecagem.

Omitir `--collection-mode` habilita o modo de compatibilidade baseado em
`target_date`, `quotes_back` e historico incremental. Isso nao significa usar o
schema legado: esse modo tambem funciona com SQLite v4.

## Logs da rodada

Estrutura tipica da coleta:

```text
data/logs/execucao/<execution-id>/
|-- _INCOMPLETA
|-- console.log
|-- execucao.json
|-- resultado.json
|-- resumo.md
`-- etapas/
    |-- scraper.md
    |-- scraper.relatorio.json
    |-- saude.json
    |-- gate-checkpoint.json
    |-- gate-publicacao.json
    |-- backup-coleta.json
    |-- backup-*.json
    `-- publicacao.json
```

A consolidacao diaria possui outro dossie e grava
`etapas/consolidacao-diaria.json`. `_INCOMPLETA` existe enquanto o processo nao
foi finalizado com seguranca.

## Auditoria semanal

`.github/workflows/auditoria-semanal.yml` roda aos domingos as `06:47 UTC`,
restaura obrigatoriamente o pacote completo do OneDrive e executa a auditoria
do banco, documentos, relacionamentos e raws. O fallback da release nao e
suficiente para essa auditoria porque ele contem apenas o SQLite.

## Paginas relacionadas

- [Comandos de Operacao](Comandos-de-Operacao)
- [Pacotes e Backups](Pacotes-e-Backups)
- [Ambiente e Configuracao](Ambiente-e-Configuracao)
- [Diagnostico do Crawler](Diagnostico-do-Crawler)
