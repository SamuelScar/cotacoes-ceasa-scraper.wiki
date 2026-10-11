# Cotacoes CEASA Scraper

Documentacao operacional do projeto de coleta, processamento, armazenamento e
publicacao de cotacoes publicas de CEASAs brasileiras.

## Visao atual

O GitHub Actions executa a coleta atual quatro vezes por dia, restaura o estado
anterior, registra um dossie por rodada e passa por gates separados de
checkpoint e publicacao. O banco operacional usa o esquema SQLite v4, no qual
cada documento pertence a uma coleta e cada cotacao aponta para o documento que
a originou.

O OneDrive preserva a arvore `data/` em camadas de continuidade e historico. A
release fixa `latest-data` publica somente o SQLite compactado para consumo. O
backfill e a auditoria possuem fluxos proprios. A integracao com Supabase e as
migracoes do esquema anterior permanecem no codigo apenas como componentes
legados e nao fazem parte da operacao atual.

## Comece aqui

- [Comandos de Operacao](Comandos-de-Operacao)
- [Ambiente e Configuracao](Ambiente-e-Configuracao)
- [Fluxo do Crawler](Fluxo-do-Crawler)
- [Pacotes e Backups](Pacotes-e-Backups)
- [Publicacao dos Dados](Publicacao-dos-Dados)

## Dados e fontes

- [Fontes e Limitacoes](Fontes-e-Limitacoes)
- [Modelo de Dados](Modelo-de-Dados)
- [Supabase - legado](Supabase)

## Manutencao e evolucao

- [Estrategias Anti Bloqueio](Estrategias-Anti-Bloqueio)
- [Diagnostico do Crawler](Diagnostico-do-Crawler)
- [Pendencias e Roadmap](Pendencias-e-Roadmap)
- [Decisoes Tecnicas](Decisoes-Tecnicas)
- [Componentes Legados](Componentes-Legados)

## Repositorio

- [README principal](https://github.com/SamuelScar/cotacoes-ceasa-scraper)
- [Actions do crawler](https://github.com/SamuelScar/cotacoes-ceasa-scraper/actions)
- [Release latest-data](https://github.com/SamuelScar/cotacoes-ceasa-scraper/releases/tag/latest-data)
