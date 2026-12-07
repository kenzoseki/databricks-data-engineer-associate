# Roteiro 3 — Pipeline medalhão com Spark Declarative Pipelines (Módulo 3)

Tempo estimado: 30 a 50 minutos. Use só recursos que o Free Edition suporta.

## Passo 1 — Bronze

Em um notebook de pipeline, defina a streaming table bronze a partir do Auto Loader do Roteiro 1.

## Passo 2 — Silver

Defina a silver com limpeza: remova nulos das chaves, converta o valor com `try_cast` para DECIMAL(10,2) e deduplique pelo id do pedido.

## Passo 3 — Expectation

Adicione uma expectation de qualidade na silver (por exemplo: valor maior que zero) e observe o que acontece com as linhas que violam a regra.

## Passo 4 — Gold

Defina a gold como uma view materializada com total de vendas por dia. Rode a pipeline (lembre: no Free Edition, 1 pipeline ativa por tipo) e confira as contagens entre as camadas.

```sql
-- Silver (SQL, dentro da pipeline declarativa)
CREATE OR REFRESH STREAMING TABLE estudos.silver.pedidos (
  CONSTRAINT valor_positivo EXPECT (valor > 0)
) AS SELECT id, try_cast(valor AS DECIMAL(10,2)) AS valor, data_pedido
FROM STREAM(LIVE.pedidos_bronze);
```

## Pronto quando

Bronze, silver e gold existem no Unity Catalog, a expectation aparece no monitoramento da pipeline e você sabe diferenciar tabela, streaming table e view materializada.

- [ ] Roteiro 3 concluído — data: ________
