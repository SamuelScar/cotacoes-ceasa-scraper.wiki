# Pendencias e Roadmap

Esta pagina lista evolucoes ainda abertas. Trabalhos concluidos, como a
modelagem SQLite v4, a reconstrucao historica e a reorganizacao dos backups do
OneDrive, nao permanecem como pendencia.

## Resumo

| Pendencia | Objetivo |
| --- | --- |
| Acompanhar o SQLite v4 em producao | Confirmar estabilidade em novas rodadas e auditorias |
| Aprimorar criterios de qualidade | Adicionar limites quantitativos com baseline confiavel |
| Definir resposta para fontes instaveis | Tratar timeouts recorrentes sem mascarar falhas |
| Melhorar desempenho dos raws | Reduzir custo de PDFs e fontes volumosas |
| Avaliar otimizacao de PDFs | Diminuir backup sem alterar bytes usados como evidencia |
| Avaliar pipeline por raw | Sobrepor processamento e download somente se necessario |
| Consolidar envio diario de e-mail | Evitar quatro e-mails quando se deseja um resumo diario |
| Remover ou reimplementar Supabase | Eliminar legado ou criar integracao compativel com v4 |
| Reduzir codigo legado | Remover componentes antigos depois do periodo de seguranca |

## Acompanhar o SQLite v4 em producao

A migracao foi concluida, mas as primeiras rodadas produtivas devem confirmar:

- ausencia de coletas pendentes ao publicar;
- deduplicacao documental por fonte e SHA-256;
- preservacao de cotacoes iguais oriundas de documentos diferentes;
- ausencia de repeticoes exatas dentro da mesma coleta;
- criacao correta dos complementos PROHORT;
- funcionamento do backfill, health check e gates;
- restauracao do `latest` e auditoria semanal sem divergencia de hash;
- crescimento esperado de coletas e cotacoes.

Use os relatorios da auditoria v4 como evidencia. Nao corrija contagens
diretamente no banco publicado sem reconstruir uma candidata e manter rollback.

## Aprimorar criterios de qualidade

O checkpoint ja valida integridade, chaves estrangeiras, banco nao vazio e
regressao da baseline. O gate de publicacao aplica politicas por fonte. Ainda
pode ser util definir limites de volume e cobertura, mas somente depois de
observar varias rodadas do modelo v4.

Antes de adicionar um limite:

1. medir distribuicao normal por fonte;
2. separar indisponibilidade real de variacao de publicacao;
3. testar o impacto em fontes opcionais e obrigatorias;
4. registrar o motivo exato no JSON do gate;
5. manter bypass apenas para o gate por fonte.

## Fontes instaveis

Historicamente, CEASA-Campinas e CEASA-RJ apresentaram timeouts com maior
frequencia; CEASA-GO e CEASA-CE tambem tiveram ocorrencias. CEASA-PR possui PDFs
ausentes ou malformados em parte do historico. CEASA-BA e CEAGESP-SP expoem
janelas limitadas.

Essas observacoes devem ser confirmadas em dossies atuais antes de qualquer
alteracao. Se continuarem relevantes, avaliar:

- retry e backoff especificos sem multiplicar carga;
- timeout por fonte;
- execucao separada para fontes muito lentas;
- politica de publicacao coerente com disponibilidade real;
- alertas baseados em falha persistente, nao em uma rodada isolada.

## Desempenho do processamento

Uma medicao historica anterior ao SQLite v4 mostrou custo concentrado em
extracao de PDF, principalmente na CEASA-PR. Ela serve apenas como indicio; uma
nova baseline deve usar os dossies atuais.

Medir separadamente:

- download por fonte;
- extracao e cache de texto dos PDFs;
- parser;
- normalizacao;
- deduplicacao e persistencia v4;
- espera e backlog da fila;
- complemento PROHORT;
- empacotamento e upload.

Otimizar somente depois de localizar o gargalo atual e comparar contagens e
hashes antes/depois.

## Otimizacao dos PDFs

`qpdf` esta disponivel e existe um servico experimental `otimizar-pdfs`, mas a
otimizacao nao faz parte do backup oficial.

Modificar um PDF altera o SHA-256 que identifica o documento. Portanto, uma
eventual adocao precisa definir se o hash representa o arquivo recebido ou o
arquivo transformado. A decisao atual e preservar os bytes originais.

Antes de mudar:

- medir reducao real por fonte;
- comparar extracao de texto e cotacoes;
- registrar PDFs reparados ou rejeitados;
- preservar o original para auditoria;
- validar impacto na deduplicacao documental.

## Pipeline produtor-consumidor por raw

O fluxo atual sobrepoe fontes: downloads rodam em paralelo e uma fonte
concluida entra na persistencia sequencial. O processamento ainda comeca por
fonte, nao por arquivo.

Uma fila por raw so deve ser priorizada se os relatorios mostrarem persistencia
como gargalo. A implementacao precisaria garantir arquivo fechado antes do
consumo, manter estados de coleta, evitar escrita SQLite concorrente e preservar
downloads parciais.

## Envio diario de e-mail

A action de e-mail ja existe e o workflow pode enviar um resumo por rodada. Como
ha quatro coletas diarias, falta decidir se o objetivo e receber quatro
relatorios ou um consolidado.

Uma solucao futura deve:

- continuar opcional;
- nao bloquear publicacao por ausencia de SMTP;
- evitar duplicidade em reexecucoes;
- identificar claramente quais rodadas compoem o resumo.

## Supabase

Supabase esta marcado como legado porque sua modelagem nao corresponde ao
SQLite v4. Ha duas alternativas validas:

1. remover servicos, dependencias e scripts depois do periodo de compatibilidade;
2. criar uma integracao nova, com schema, carga inicial, incremental, validacao
   e rollback especificos para o v4.

Nao existe pendencia de "melhorar o incremental antigo": ele deve ser
substituido ou removido, nao ampliado.

## Reducao do legado

Depois que os backups v4 e o rollback necessario estiverem estabilizados,
avaliar a remocao de:

- storage e migracoes do SQLite anterior;
- scripts de proveniencia e baseline antigas;
- workflow pontual de migracao de backups;
- servicos Supabase e pgloader;
- suporte de criacao ou documentacao operacional de formatos obsoletos.

Antes de remover, confirmar se ainda existe algum snapshot que dependa dessas
ferramentas e preservar instrucoes historicas fora do caminho operacional.
