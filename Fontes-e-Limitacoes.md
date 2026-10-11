# Fontes e Limitacoes

As fontes e suas politicas operacionais ficam em `config/fontes.json`. O
registro de coletores e parsers fica em `src/cotacoes_ceasa/sources/registry.py`.

## Fontes configuradas

| Slug | Formato | Historico manual | Backfill controlado | Publicacao | Limitacao principal |
| --- | --- | --- | --- | --- | --- |
| `ceasa-pe` | HTML | Sim | Ativo | Obrigatoria | Categorias e datas sao descobertas na pagina |
| `ceasa-mg` | HTML | Nao | Inativo | Obrigatoria | Somente a ultima cotacao por entreposto |
| `ceasa-pr` | HTML + PDF | Sim | Inativo | Obrigatoria | Estrutura historica suportada a partir de 2022 |
| `ceasa-campinas` | HTML + PDF | Sim | Inativo | Opcional | Layouts antigos sem data confiavel sao rejeitados |
| `ceasa-go` | HTML + PDF | Sim | Inativo | Obrigatoria | Navega por ano, mes e PDF diario |
| `ceasa-ce` | HTML + PDF | Nao | Inativo | Obrigatoria | Somente os boletins atuais |
| `ceasa-rj` | HTML + PDF | Sim | Inativo | Obrigatoria | Navega por ano, mes e PDF diario |
| `ceasa-ba` | HTML + PDF | Limitado a 1 anterior | Inativo | Opcional | A pagina expoe uma janela curta e pode recusar algumas origens |
| `ceasa-df` | HTML + PDF | Nao | Inativo | Obrigatoria | Somente o boletim SIMA atual |
| `ceagesp-sp` | HTML | Limitado a 10 anteriores | Inativo | Obrigatoria | A pagina expoe apenas uma janela recente |
| `ceasa-es` | HTML | Sim | Inativo | Obrigatoria | Cada mercado possui datas independentes |

Todas as fontes usam atualmente `max_staleness_days=7`. A atualidade aparece no
relatorio de saude; o gate tambem rejeita data futura e ausencia total de dados.

## Modos de coleta

### `current`

Usado pelo workflow de publicacao. Forca `target_date` vazio,
`quotes_back=0` e historico incremental desligado, independentemente dos
valores historicos presentes no `.env`:

```bash
docker compose run --rm app \
  --download-and-process \
  --collection-mode current
```

### `backfill`

Executa historico incremental somente para fontes com
`backfill_enabled=true`. No estado atual, apenas `ceasa-pe` esta habilitada:

```bash
docker compose run --rm app \
  --download-and-process \
  --collection-mode backfill \
  --quotes-back 100
```

O modo exige `--quotes-back` maior que zero ou `infinito` e nao aceita
`--target-date`. O cursor e o resultado ficam na tabela `controle_backfill`. Se a
fonte conclui sem ampliar a data mais antiga, ela entra em
`paused_for_recheck` por 30 dias. Para reabrir deliberadamente uma fonte:

```bash
docker compose run --rm app \
  --source ceasa-pe \
  --reset-backfill-state
```

### Compatibilidade sem modo nomeado

Omitir `--collection-mode` preserva os comandos anteriores. O codigo chama
esse comportamento de legado, mas ele funciona com o SQLite v4 e nao seleciona
o schema antigo. Nesse modo,
`--target-date`, `--quotes-back` e `COTACOES_INCREMENTAL_HISTORY` continuam
validos. CEASA-MG, CEASA-CE e CEASA-DF nao aceitam historico; em lotes com todas
as fontes, a janela delas e zerada automaticamente.

`quotes_back` conta datas encontradas, nao dias corridos. O valor `infinito`
busca da data mais nova para a mais antiga e encerra depois de 366 tentativas
consecutivas sem encontrar uma cotacao anterior.

## Politica de publicacao

`publication_policy` controla o gate da GitHub Release:

- `required`: ausencia de dados, data futura ou falha de persistencia apos um
  download concluido pode bloquear a publicacao;
- `optional`: os mesmos problemas sao registrados como aviso;
- `disabled`, `backfill_only` e `unsupported`: a fonte e ignorada pelo gate da
  coleta atual.

Uma falha ou download parcial fica registrado no relatorio de saude. O gate de
checkpoint continua independente dessas politicas e protege a integridade e a
baseline do banco.

## PROHORT

O `ProhortDiario.txt` da CONAB e usado somente como complemento. Os scrapers
individuais permanecem como origem principal porque podem fornecer historico
mais longo, dados mais recentes ou campos ausentes no PROHORT.

O complemento compara CEASA, data, produto e unidade. Correspondencias
ambiguas ou sem mapeamento confiavel nao alteram registros existentes. No v4,
o CSV e preservado como raw de uma coleta `prohort`; preenchimentos de
`preco_comum` ficam registrados em `cotacao_complementos`. A URL fica em
`config/prohort.json` e `COTACOES_COMPLEMENT_PROHORT` decide se o complemento
roda automaticamente depois da persistencia.

## Adicionar uma fonte

1. Adicionar metadados, atualidade, backfill e politica em
   `config/fontes.json`.
2. Criar coletor e parser especificos.
3. Registrar a fonte em `sources/registry.py`.
4. Reutilizar `HttpClient`, normalizadores e o `SQLiteV4Storage`.
5. Garantir que downloads, erros e duplicidades atualizem o estado da coleta.
6. Definir `publication_policy`, atualidade e suporte a backfill.
7. Registrar nesta pagina somente limitacoes relevantes para operacao.
