# Roteiro 1 — Ingestão: COPY INTO e Auto Loader (Módulo 1)

Tempo estimado: 30 a 50 minutos. Use só recursos que o Free Edition suporta.

## Passo 1 — Suba o arquivo de exemplo

Suba o arquivo `pedidos-exemplo.csv` desta pasta para o Volume `bronze` (ex.: `/Volumes/estudos/bronze/arquivos/pedidos/`).

O arquivo tem 12 linhas, com a coluna `valor` como texto e 2 linhas malformadas de propósito — é assim que você vê o comportamento de cada modo de ingestão com dados sujos.

## Passo 2 — COPY INTO

Crie a tabela bronze com COPY INTO a partir do Volume:

```sql
COPY INTO estudos.bronze.pedidos
FROM '/Volumes/estudos/bronze/arquivos/pedidos/'
FILEFORMAT = CSV
FORMAT_OPTIONS ('header' = 'true');
```

Rode o COPY INTO de novo sem mudar o arquivo: nada novo deve entrar. Depois acrescente linhas ao arquivo e rode outra vez: só as linhas novas entram. É a carga incremental do COPY INTO funcionando.

## Passo 3 — Auto Loader

Repita a ingestão com Auto Loader (formato `cloudFiles`) apontando para o Volume, com `schemaLocation` em um checkpoint no Volume e a coluna `_rescued_data` visível. Observe como as linhas malformadas vão parar na coluna de dados resgatados em vez de quebrar a carga.

## Passo 4 — Confira

Em um notebook SQL, confira contagens, tipos e as linhas resgatadas:

```sql
SELECT count(*) AS total FROM estudos.bronze.pedidos;
SELECT * FROM estudos.bronze.pedidos WHERE _rescued_data IS NOT NULL;
```

## Pronto quando

Você consegue explicar, sem olhar, quando escolher COPY INTO (carga incremental simples de arquivos) e quando escolher Auto Loader (streaming, escala e evolução de schema). Anote essa explicação com suas palavras no notebook.

- [ ] Roteiro 1 concluído — data: ________
