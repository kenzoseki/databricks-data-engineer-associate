# Roteiro 2 — Orquestração: um Lakeflow Job de verdade (Módulo 2)

Tempo estimado: 30 a 50 minutos. Use só recursos que o Free Edition suporta.

## Passo 1 — Os dois notebooks

Crie o notebook `tarefa_ingestao` (roda o COPY INTO do Roteiro 1) e o notebook `tarefa_transformacao` (lê a bronze e grava uma silver simples).

## Passo 2 — O job

Em Jobs, crie o job `job_pedidos_diario` com as duas tarefas em sequência: a transformação só roda se a ingestão tiver sucesso.

## Passo 3 — Trigger e execução

Adicione um trigger agendado (por exemplo, todo dia às 7h) e rode manualmente uma vez. Abra o histórico e o DAG da execução.

## Passo 4 — Falha e repair run

Force um erro na segunda tarefa (por exemplo, referencie uma tabela inexistente), rode de novo, use o Repair run corrigindo só a tarefa que falhou e confira o resultado.

## Pronto quando

Você sabe onde ver status, duração e causa de falha no histórico do job, e a diferença prática entre trigger agendado, por chegada de arquivo e por atualização de tabela.

- [ ] Roteiro 2 concluído — data: ________
