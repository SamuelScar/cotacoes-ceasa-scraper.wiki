# Supabase

> **LEGADO:** a integracao com Supabase foi desenvolvida para o esquema SQLite
> anterior e nao funciona com o banco v4 atual. Ela nao participa dos
> workflows de producao, backup, auditoria ou publicacao.

O artefato oficial para consumo e `cotacoes.sqlite.xz`, publicado na release
fixa `latest-data`. Nao configure Supabase para uma instalacao nova.

## Protecao existente

Os servicos abaixo ainda aparecem no `docker-compose.yml` por compatibilidade
historica:

```text
sincronizar-supabase
substituir-supabase
migrar-supabase-pgloader
```

Os dois comandos da CLI detectam o esquema do SQLite e recusam o v4 com uma
mensagem explicita. O script do `pgloader` tambem depende das tabelas antigas e
nao deve ser usado com o modelo atual.

As variaveis `COTACOES_SUPABASE_DATABASE_URL` e
`COTACOES_SUPABASE_BATCH_SIZE` permanecem no `.env.example` apenas porque o
codigo legado ainda existe. Elas nao sao necessarias para operar o crawler.

## Referencia historica

No esquema antigo, a integracao oferecia:

- sincronizacao incremental de IDs ainda nao enviados;
- substituicao completa das tabelas gerenciadas;
- retomada por `cotacoes_sync_runs` e `cotacoes_sync_watermarks`;
- migracao completa excepcional com `pgloader`;
- habilitacao de RLS nas tabelas gerenciadas.

Essa implementacao conhece tabelas e relacionamentos que foram removidos ou
alterados no SQLite v4. Portanto, ter uma connection string valida nao torna a
sincronizacao compativel.

## Condicoes para uma reativacao futura

Retomar Supabase exige uma nova integracao, nao apenas remover o bloqueio. Antes
de reativar, sera necessario:

1. definir um schema PostgreSQL equivalente ao SQLite v4;
2. mapear coletas, documentos duplicados, cotacoes e complementos PROHORT;
3. definir estrategia de carga inicial e sincronizacao incremental;
4. preservar IDs e chaves estrangeiras sem depender das tabelas legadas;
5. dimensionar armazenamento, transferencia e tempo de execucao;
6. criar validacao de contagens e rollback;
7. atualizar ou remover os servicos e scripts antigos.

Ate que esse trabalho seja feito, qualquer procedimento antigo de Supabase deve
ser tratado somente como referencia historica.
