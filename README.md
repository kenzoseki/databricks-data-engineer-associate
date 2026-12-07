# Databricks Data Engineer Associate — Estudos

Repositório de estudos para a certificação **Databricks Certified Data Engineer Associate**.

- **Prova até:** 31/01/2027 (domingo). Recomendado agendar entre 25 e 29/01.
- **Onde estudar:** Databricks Customer Academy — Data Engineer Learning Plan (trilha Associate).
- **Onde praticar:** Databricks Free Edition (gratuito, computação serverless).
- **Ritmo:** cerca de 1 hora por dia, de segunda a sexta.
- **Ponto de partida:** 8 de 63 aulas concluídas em 06/12/2026 — faltam 55.

## A prova em números

| Item | Detalhe oficial |
| --- | --- |
| Questões | 45 de múltipla escolha |
| Tempo | 90 minutos (média de 2 min por questão) |
| Taxa | US$ 200, mais impostos |
| Formato | Online supervisionada ou em centro de testes |
| Pré-requisito | Nenhum obrigatório; recomendados treinamento e 6 meses de prática |
| Validade | 2 anos |
| Nota de corte | A Databricks não publica |

## Os 7 domínios (pesos oficiais)

| Domínio | Peso | Prioridade |
| --- | --- | --- |
| 1. Databricks Intelligence Platform | 6% | Revisão rápida |
| 2. Data Ingestion and Loading | 21% | Máxima |
| 3. Data Transformation and Modeling | 22% | Máxima |
| 4. Working with Lakeflow Jobs | 16% | Alta |
| 5. Implementing CI/CD | 10% | Média |
| 6. Troubleshooting, Monitoring and Optimization | 10% | Média |
| 7. Governance and Security | 15% | Alta |

Transformação e ingestão somam 43% da prova: são a prioridade absoluta.

> Atenção à nomenclatura atual: Lakeflow Jobs (antes Workflows), Lakeflow Spark Declarative Pipelines (antes Delta Live Tables) e Declarative Automation Bundles (antes Databricks Asset Bundles). Material antigo usa os nomes anteriores.

## Os 4 módulos

| Módulo | Pasta | Status |
| --- | --- | --- |
| 1. Data Ingestion with Lakeflow Connect | `01-ingestao-lakeflow-connect/` | 2 de 15 aulas |
| 2. Deploy Workloads with Lakeflow Jobs | `02-lakeflow-jobs/` | 2 de 15 aulas |
| 3. Build Data Pipelines with Apache Spark Declarative Pipelines | `03-pipelines-declarativas/` | 2 de 15 aulas |
| 4. DevOps Essentials for Data Engineering | `04-devops-governanca/` | 2 de 18 aulas |

Cada pasta tem o roteiro prático do módulo, para fazer no Free Edition logo depois de terminar as aulas.

## Mapa do repositório

- `01-ingestao-lakeflow-connect/` — Roteiro 1 (COPY INTO e Auto Loader) + CSV de exemplo
- `02-lakeflow-jobs/` — Roteiro 2 (Lakeflow Job com 2 tarefas, trigger e repair run)
- `03-pipelines-declarativas/` — Roteiro 3 (pipeline medalhão bronze/silver/gold com expectation)
- `04-devops-governanca/` — Roteiro 4 (Git Folders, GRANT/REVOKE, bundle mínimo)
- `simulados/` — protocolo dos simulados e tabela de acertos por domínio
- `cronograma.md` — plano dia a dia até a prova

## Setup da área de prática (Free Edition, faça uma vez)

1. Entre no workspace Free Edition.
2. No Catalog, crie um catálogo de estudos (ex.: `estudos`) com os schemas `bronze`, `silver` e `gold`.
3. Crie um Volume em `bronze` para subir arquivos CSV e JSON de exemplo.
4. Crie uma pasta de notebooks chamada `Certificacao-Associate`, com um notebook por roteiro prático.
5. Deixe o SQL Warehouse 2X-Small criado e nomeado como `warehouse-estudos`.

## Limites do Free Edition (oficiais)

- Somente computação serverless; sem clusters clássicos.
- 1 SQL Warehouse, tamanho máximo 2X-Small.
- Máximo de 5 tarefas de job simultâneas por conta.
- 1 pipeline ativa por tipo de pipeline.
- Cota diária de uso; se estourar, o compute para até o fim do dia (os dados não são apagados).
- Só Python (PySpark) e SQL. R e Scala não são suportados.
- Conectores Lakeflow Connect com CDC não rodam aqui (precisam de compute clássico).

## Fontes oficiais

- Exam Guide oficial (mai/2026, PDF): https://www.databricks.com/sites/default/files/2026-05/databricks-certified-data-engineer-associate-exam-guide-may-2026-000.pdf
- Exam Guide oficial (ago/2026, PDF): https://www.databricks.com/sites/default/files/2026-10/Databricks-Certified-Data-Engineer-Associate-Exam-Guide-August-2026.pdf
- Limites do Free Edition: https://docs.databricks.com/aws/en/getting-started/free-edition-limitations
- Customer Academy: https://customer-academy.databricks.com/learn/course/1511
- Catálogo — Data Ingestion with Lakeflow Connect: https://www.databricks.com/training/catalog/data-ingestion-with-lakeflow-connect-1808
