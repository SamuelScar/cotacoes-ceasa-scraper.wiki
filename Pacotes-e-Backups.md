# Pacotes e Backups

O projeto usa dois artefatos diferentes para reduzir custo de armazenamento e manter recuperacao completa.

## OneDrive

O OneDrive guarda o backup completo, com `data/`, raws, cache, relatorios e SQLite.

Artefato padrao:

```text
ceasa-data-full-latest.tar.xz
```

Esse pacote e a fonte principal para reconstruir o estado completo do scraper.

## GitHub Release

A release fixa `latest-data` publica apenas o banco pronto para consumo.

Artefato padrao:

```text
cotacoes.sqlite.xz
```

Esse arquivo e menor e serve para consumo dos dados sem carregar todos os raws.

## Compatibilidade

Os novos artefatos usam `.xz`. O script ainda consegue restaurar `.tar.gz`
legado, mas nao cria novos pacotes gzip. Compactacoes novas de `data/` devem
usar `.tar.xz` e compactacoes novas do banco devem usar `.sqlite.xz`.

## Paginas relacionadas

- [Comandos de Operacao](Comandos-de-Operacao)
- [Ambiente e Configuracao](Ambiente-e-Configuracao)
- [Decisoes Tecnicas](Decisoes-Tecnicas)
