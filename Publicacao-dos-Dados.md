# Publicacao dos Dados

O projeto separa consumo publico de continuidade operacional. GitHub Release e
OneDrive recebem artefatos diferentes e possuem gates diferentes.

## GitHub Release

A release fixa `latest-data` publica somente:

```text
cotacoes.sqlite.xz
```

O asset contem o SQLite v4 pronto para consulta. Ele nao inclui raws, cache de
PDF, logs nem outros arquivos de `data/`. A URL permanece estavel porque o asset
anterior e substituido:

```text
https://github.com/SamuelScar/cotacoes-ceasa-scraper/releases/download/latest-data/cotacoes.sqlite.xz
```

A release so e atualizada quando o gate estrutural e o gate por fonte aprovam a
rodada, ou quando um bypass manual valido e aplicado ao segundo gate.

## OneDrive

Quando habilitado, o OneDrive armazena:

```text
backups/staging/ceasa-data-AAAAMMDD-HHMMSS.zip
backups/latest/ceasa-data-latest.zip
backups/history/daily/ceasa-data-AAAAMMDD.tar.xz
backups/history/deep/ceasa-data-AAAAMMDD.zpaq
backups/audit/backup-AAAAMMDD-HHMMSS.json
```

Os pacotes incluem a arvore `data/`: SQLite, raws, cache, logs e demais
artefatos operacionais. Os manifestos registram inventario, algoritmos,
tamanhos, duracao, SHA-256, uploads, retencao, quota e contexto da execucao.

## Separacao dos workflows

### Coleta imediata

Depois do gate de checkpoint, `scraper-release.yml` cria um unico ZIP e publica
os mesmos bytes em:

- `staging`, com timestamp e sem sobrescrever outras rodadas;
- `latest`, substituindo atomicamente o pacote de restauracao corrente;
- `audit`, com o manifesto daquela coleta.

Essa etapa nao cria `daily` ou `deep` e nao executa retencao historica.

### Consolidacao diaria

`consolidar-backups-diarios.yml` seleciona o staging valido mais recente da
data, confere seu manifesto e SHA-256, restaura-o e cria:

- um TAR.XZ em `history/daily`;
- um ZPAQ em `history/deep`;
- um manifesto de consolidacao em `audit`.

Somente depois da consolidacao valida a retencao pode remover pacotes antigos.
Stagings so se tornam elegiveis para remocao quando sua data possui consolidacao
comprovada.

## Resultado dos gates

| Situacao | Backup completo | Release publica |
| --- | --- | --- |
| Gate de checkpoint reprovado | Nao | Nao |
| Checkpoint aprovado e gate por fonte reprovado | Sim, staging/latest | Nao |
| Ambos aprovados | Sim, staging/latest | Sim |
| Gate por fonte ignorado manualmente | Sim | Sim, com excecao registrada |

Salvar um checkpoint completo no OneDrive mesmo quando a release e preservada
permite diagnosticar e recuperar a rodada sem apresentar aquele SQLite como o
snapshot publico aprovado.

## Consumo do banco

Para baixar e restaurar o asset na raiz do repositorio:

```bash
curl -fL -o cotacoes.sqlite.xz \
  https://github.com/SamuelScar/cotacoes-ceasa-scraper/releases/download/latest-data/cotacoes.sqlite.xz

docker compose run --rm \
  --user "$(id -u):$(id -g)" \
  --entrypoint python app \
  scripts/cotacoes.py descompactar-banco \
  --arquivo cotacoes.sqlite.xz
```

O comando valida o SQLite antes de substituir `data/cotacoes.sqlite`.

## Retencao padrao

| Camada | Retencao |
| --- | ---: |
| `latest` | Somente o ZIP atual |
| `staging` | 2 dias, apenas apos consolidacao comprovada |
| `daily` | 7 dias |
| `deep` | 30 dias |
| `audit` | 365 dias |

A limpeza usa `America/Sao_Paulo`, aceita somente nomes conhecidos e atua
exclusivamente nos diretorios gerenciados.

## O que e legado

- Pacotes completos nao devem voltar para a GitHub Release.
- Novos artefatos `.gz` nao sao aceitos; `.tar.gz` existe apenas na restauracao
  de pacotes antigos.
- A sincronizacao Supabase nao faz parte da publicacao e e incompativel com o
  SQLite v4.
- O workflow de migracao de backups antigos foi um processo pontual concluido,
  nao uma etapa recorrente.

Consulte [Pacotes e Backups](Pacotes-e-Backups) para restauracao, manifestos e
procedimentos manuais.
