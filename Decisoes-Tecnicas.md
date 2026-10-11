# Decisoes Tecnicas

Este documento registra decisoes vigentes que afetam manutencao e operacao.

## Coleta

- Cada fonte possui coletor e parser proprios.
- Categorias, datas e links sao descobertos na fonte quando possivel.
- Producao usa `--collection-mode current` e busca somente a publicacao atual.
- Backfill usa um fluxo separado, apenas para fontes habilitadas.
- O modo sem nome preserva a janela historica por compatibilidade.
- `quotes_back` conta datas encontradas, nao dias corridos.
- `quotes_back=infinito` para depois de 366 tentativas sem data anterior.
- Falhas pontuais de categoria nao interrompem outras categorias.
- Fontes diferentes podem baixar em paralelo, mas cada fonte e sequencial.
- A persistencia SQLite possui um unico consumidor.
- Layouts ou campos sem interpretacao confiavel sao rejeitados ou mantidos
  nulos; nao se inventam valores.

## Documentos e SQLite v4

- Bancos novos usam `PRAGMA user_version = 4`.
- Toda tentativa de download possui uma linha em `coletas`, inclusive falhas e
  duplicidades.
- O documento canonico e identificado por `fonte_id + SHA-256` dos bytes
  originais.
- Uma tentativa repetida aponta para a coleta canonica e nao guarda outro raw.
- Se o raw canonico sumiu, uma copia identica pode repor o arquivo.
- Cada cotacao aponta diretamente para a coleta que a originou.
- Repeticoes exatas dentro da mesma coleta sao descartadas.
- Cotacoes iguais de documentos diferentes sao preservadas.
- Categoria, entreposto, apresentacao, variedade, classificacao e procedencia
  podem ficar ausentes quando nao forem identificados com seguranca.
- Precos negativos ou cotacoes sem data/sem preco sao rejeitados.
- A ordem entre preco minimo, comum e maximo nao e corrigida automaticamente.

## PROHORT

- PROHORT e fonte secundaria e possui suas proprias coletas e raws.
- Ele preenche somente `preco_comum` vazio quando a correspondencia e segura.
- A alteracao fica registrada em `cotacao_complementos`.
- Correspondencias ambiguas nao alteram o banco.
- A URL fica versionada em `config/prohort.json`.

## Workflows

- Coleta, consolidacao, auditoria e migracao compartilham o grupo de
  concorrencia `latest-data-release`.
- `DATA_MIGRATION_LOCKED` interrompe os workflows operacionais antes de baixar
  dados.
- Nenhuma coleta inicia sem restaurar um estado anterior valido.
- O gate de checkpoint decide se o estado completo pode sair do runner.
- O gate por fonte decide separadamente se a release publica pode ser trocada.
- Um bypass manual nunca ignora o checkpoint estrutural.
- Containers que escrevem dados usam o UID/GID do runner.
- Pipelines com `tee` preservam separadamente o codigo do comando principal e
  o codigo da gravacao do log.

## Publicacao e backups

- `latest-data` contem somente `cotacoes.sqlite.xz`.
- O backup completo fica no OneDrive.
- Cada coleta aprovada cria um ZIP e o publica em staging e latest.
- Daily e deep sao produzidos por uma consolidacao diaria separada.
- A consolidacao escolhe o staging valido mais recente da data.
- Publicacoes remotas usam temporario, validacao e promocao.
- O `latest` anterior possui rollback.
- A retencao so roda apos prova de camadas validas.
- Staging so pode ser removido depois de consolidacao comprovada.
- ZIP e usado pela restauracao rapida, TAR.XZ pelo historico recente e ZPAQ
  metodo 4 pelo historico de maior compressao.
- A GitHub Release nunca recebe raws, cache ou logs.

## Auditoria

- A auditoria e somente leitura e verifica se o banco mudou durante a execucao.
- O entrypoint reconhece banco v4 e legado, mas usa regras proprias para cada
  modelo.
- No v4, duplicidade documental e validada por fonte/hash.
- Cotacoes repetidas so sao erro quando identicas dentro da mesma coleta.
- A verificacao de raws usa os bytes exatos e procura tambem em `old/` e ZIPs.
- A auditoria semanal exige o pacote completo do OneDrive; o SQLite da release
  nao e suficiente.

## Legado

- O schema v3, `cotacao_proveniencias`, chaves comerciais antigas e scripts de
  baseline nao fazem parte do modelo atual.
- Supabase e pgloader sao incompativeis com SQLite v4 e permanecem desativados.
- A migracao dos antigos backups do OneDrive foi concluida e nao e recorrente.
- TAR.GZ e aceito apenas para restauracao historica.
- Compatibilidade no codigo nao significa suporte operacional para uso novo.

## Acesso HTTP

- O cliente aplica delay, jitter, cache por execucao e backoff.
- HTTP 403 interrompe imediatamente a fonte.
- HTTP 408, 429, 500, 502, 503, 504 e falhas temporarias podem ser repetidos.
- `Retry-After` e respeitado.
- HTTP 404 e 410 representam recurso historico ausente e nao recebem retry.
- O projeto nao usa proxy, rotacao de IP ou fingerprint para contornar bloqueio.
