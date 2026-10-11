# Modelo de Dados

O arquivo padrao e `data/cotacoes.sqlite`. Bancos novos usam o esquema SQLite
v4, identificado por `PRAGMA user_version = 4` e pela coluna `fonte_id` em
`coletas`.

O codigo detecta automaticamente bancos legados para evitar que uma operacao
v4 seja aplicada silenciosamente ao modelo errado. Essa compatibilidade nao
torna o esquema antigo parte da operacao atual.

## Tabelas do SQLite v4

| Tabela | Responsabilidade |
| --- | --- |
| `fontes` | Fonte coletada, URL base e UF |
| `entrepostos` | Mercado ou unidade pertencente a uma fonte |
| `categorias` | Categoria identificada no documento, quando disponivel |
| `produtos` | Nome canonico conservador do produto |
| `produto_aliases` | Texto original do produto publicado pela fonte |
| `apresentacoes` | Texto original da unidade e sua decomposicao normalizada |
| `coletas` | Cada tentativa de download e processamento de um documento |
| `cotacoes` | Cotacoes extraidas, sempre vinculadas a uma coleta |
| `cotacao_complementos` | Historico de campos preenchidos pelo PROHORT |
| `controle_backfill` | Cursor e estado do historico controlado por fonte/categoria |
| `schema_migrations` | Marcadores e detalhes da criacao ou evolucao do esquema |

Relacionamentos principais:

```text
fontes ----< coletas ----< cotacoes
   |                         >---- entrepostos
   |                         >---- produto_aliases ----> produtos ----> categorias
   |                         >---- apresentacoes
   |
   `----< controle_backfill >---- categorias

coletas ----< cotacao_complementos >---- cotacoes
```

## Coletas e documentos

`coletas` representa uma tentativa, inclusive quando ela falha ou encontra um
documento repetido. Os estados persistidos sao:

| Status | Significado |
| --- | --- |
| `pendente` | A tentativa foi iniciada e ainda nao foi consolidada |
| `processada` | O raw foi preservado e o processamento terminou |
| `descartada_duplicada` | O mesmo documento ja existia para a fonte |
| `erro_download` | A obtencao do documento falhou |
| `erro_processamento` | O raw foi obtido, mas parsing, validacao ou persistencia falhou |

Uma coleta canonica registra `fonte_id`, URL de origem, caminho relativo do raw,
SHA-256 dos bytes originais, horarios e eventual erro. Uma tentativa duplicada
nao conserva outra copia do raw: ela aponta para a coleta canonica em
`duplicada_de_id`.

## Regra de deduplicacao documental

A identidade de um documento e:

```text
fonte_id + SHA-256 dos bytes originais
```

O nome do arquivo e a data da tentativa nao fazem parte dessa identidade. Se o
mesmo conteudo reaparecer na mesma fonte, a nova tentativa e registrada como
`descartada_duplicada`. Se o raw canonico estiver ausente, a nova copia pode
repor o arquivo sem criar uma segunda coleta canonica.

O hash deve ser calculado antes de qualquer decodificacao. Em HTML, calcular o
hash sobre a string decodificada pode alterar os bytes e quebrar a regra.

## Regra de duplicidade das cotacoes

Cada linha de `cotacoes` pertence a exatamente uma coleta. Repeticoes exatas
emitidas pelo parser dentro da mesma coleta sao removidas antes da persistencia.
A comparacao considera:

- coleta;
- categoria, produto, apresentacao e entreposto;
- data, variedade, classificacao e procedencia;
- precos minimo, comum e maximo;
- situacao de mercado.

Cotacoes iguais vindas de documentos diferentes sao preservadas. Essa regra e
intencional: documentos distintos sao observacoes distintas, mesmo quando o
conteudo comercial coincide.

O esquema v4 nao usa mais `chave_identidade`, `chave_unica` nem
`cotacao_proveniencias`. Esses campos e tabelas pertencem ao modelo legado.

## Produtos, categorias e apresentacoes

`produto_aliases.texto_original` preserva o texto da fonte. `produtos.nome`
guarda uma forma canonica conservadora e pode apontar para uma categoria.
Categoria, entreposto e apresentacao podem ficar ausentes quando nao forem
identificados com seguranca.

`apresentacoes` preserva o texto original e pode derivar:

- unidade normalizada;
- embalagem;
- quantidade minima e maxima;
- detalhe adicional.

Valores nao reconhecidos nao recebem inferencias agressivas. A cotacao tambem
preserva `variedade`, `classificacao`, `procedencia` e `situacao_mercado` quando
esses campos existem na fonte.

## PROHORT

O PROHORT e registrado como fonte e cada download do CSV gera sua propria
coleta e raw. Quando uma correspondencia confiavel e encontrada, ele preenche
somente `preco_comum` vazio.

Cada alteracao fica em `cotacao_complementos`, com a cotacao alterada, a coleta
PROHORT de origem, o campo, os valores anterior e novo e o horario. O modelo
tambem permite inserir uma cotacao PROHORT quando ainda nao existe uma cotacao
equivalente e ha um destino confiavel.

## Backfill

`controle_backfill` guarda um estado geral por fonte ou um estado por
fonte/categoria. Os estados aceitos sao `complete`, `partial`,
`paused_for_recheck`, `exhausted` e `failed`.

A tabela registra cursor de data, tentativas consecutivas sem progresso,
proxima verificacao, ultimo erro e horario de atualizacao. Uma fonte pausada sem
progresso e reavaliada depois de 30 dias, salvo quando o estado e removido pela
CLI.

## Integridade

- Toda cotacao precisa de uma coleta, uma data e pelo menos um preco.
- Precos negativos sao rejeitados pelo codigo e por `CHECK` no SQLite.
- A ordem entre preco minimo, comum e maximo nao e corrigida automaticamente.
- Chaves estrangeiras sao ativadas durante as gravacoes.
- A escrita permanece sequencial mesmo quando downloads usam varios workers.
- O gate de checkpoint executa `PRAGMA quick_check` e
  `PRAGMA foreign_key_check`.
- A auditoria integral pode usar `PRAGMA integrity_check`, conferir estados,
  relacionamentos, duplicidades, complementos, backfill, raws e SHA-256.

## Migracao do modelo anterior

A migracao para o v4 foi feita por reconstrucao: os raws preservados foram
reprocessados em um banco novo, aplicando as regras atuais. Nao foi feita uma
conversao destrutiva das tabelas do snapshot original.

Os seguintes componentes continuam no repositorio somente para reconhecer ou
tratar bancos antigos:

```text
src/cotacoes_ceasa/storage/sqlite.py
scripts/preparar_proveniencia_sqlite.py
scripts/preparar_baseline_sqlite.py
src/cotacoes_ceasa/workflows/provenance.py
src/cotacoes_ceasa/workflows/deduplication.py
```

Eles nao devem ser usados para evoluir o banco v4. As operacoes de proveniencia
e baseline recusam explicitamente o esquema atual. Consulte
[Componentes Legados](Componentes-Legados) antes de lidar com um snapshot
antigo.
