# Roteiro 4 — DevOps e governança: Git, permissões e bundle (Módulo 4)

Tempo estimado: 30 a 50 minutos. Use só recursos que o Free Edition suporta.

## Passo 1 — Git Folder

Conecte uma Git Folder ao workspace, crie uma branch de estudo, mova os notebooks dos roteiros para ela, faça commit e push.

## Passo 2 — Permissões

No SQL, crie um grupo de leitura fictício no workspace (ou use um grupo existente) e pratique o ciclo completo de permissões em uma tabela gold:

```sql
GRANT SELECT ON TABLE estudos.gold.vendas_por_dia TO `analistas`;

SHOW GRANTS ON TABLE estudos.gold.vendas_por_dia;

REVOKE SELECT ON TABLE estudos.gold.vendas_por_dia FROM `analistas`;
```

## Passo 3 — Bundle mínimo

Monte o `databricks.yml` desta pasta declarando o job do Roteiro 2, valide com o Databricks CLI (`bundle validate`) e faça o deploy para um target dev. Se o CLI não estiver disponível no seu ambiente, monte o arquivo e revise a estrutura à mão.

## Passo 4 — Mascaramento

Teste mascaramento: crie uma view da silver com uma coluna mascarada para um grupo e compare o resultado entre usuários ou grupos.

## Pronto quando

Você diferencia tabela gerenciada de externa, sabe em que nível da hierarquia (catálogo, schema, tabela) cada GRANT se aplica e consegue explicar o que um bundle promove entre dev, test e prod.

- [ ] Roteiro 4 concluído — data: ________
