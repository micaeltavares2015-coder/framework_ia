# Recomendações para construir uma API eficaz e eficiente

Lições tiradas da otimização desta API com 1 milhão de linhas por tabela (PostgreSQL, FastAPI, 2 CPUs no servidor da API). Os números são medições reais nesse cenário; onde algo não foi verificado, diz-se.

## 1. Meça antes de otimizar

- **Meça onde está o tempo.** Um endpoint "lento" pode ser a query, a serialização, a rede ou a fila de pedidos. Aqui, uma página de 500 linhas custava 0,1 s no servidor e 2 a 5 s medida de fora: o resto era o download de 800 KB.
- **Meça no sítio certo.** Testes de carga feitos de um portátil medem o portátil. Corra-os perto do servidor, ou meça `localhost` no servidor.
- **Separe primeiro-pedido de pedidos seguintes.** A cache esconde o custo real. Esvazie-a antes de medir o pior caso.
- **Use `EXPLAIN (ANALYZE)`** e leia os nós: `Seq Scan` numa tabela grande, `Sort Method: external merge` (ordenou em disco), junções que ignoram o índice.
- **Compare antigo e novo na mesma sessão**, intercalados, e confirme que os resultados são idênticos antes de comparar tempos. A BD partilhada oscila.
- **Dados sintéticos têm de parecer reais.** Resolvidas sem data de resolução esconderam o problema da ordenação. Um host com uma só vulnerabilidade esconde o ganho dos agregados por host.

## 2. Paginação

- **Todas as listas têm limite máximo.** Sem limite, um endpoint devolveu 160 MB em 179 s. Fixe um máximo por endpoint e rejeite acima dele (422).
- **`OFFSET` custa proporcionalmente à profundidade.** A `skip=60000` uma lista demorou 0,93 s; por cursor, 0,20 s em qualquer página.
- **Prefira cursor (keyset) para percorrer tudo.** O cursor é a chave de ordenação da última linha: `(data, id)`. Peça `limit + 1` linhas para saber se há mais e devolva `next_cursor` (nulo na última página).
- **A ordenação tem de ser total e estável.** Termine sempre com uma chave única (`id`). Com `NULLS LAST` trate o ramo dos nulos à parte.
- **O cursor é opaco** (base64 de JSON) e validado: cursor inválido dá 400; cursor mais `skip` dá 400.
- **O total é caro; torne-o opcional.** Um `COUNT` com junções sobre 770 mil linhas custou 1,5 a 2,5 s. Ofereça `include_count=false`, e devolva `has_more` sem contar.
- **Mantenha `skip` por compatibilidade**, mas documente o cursor como o caminho recomendado.

## 3. Consultas SQL

- **Duas fases em listas largas.** Primeiro só os ids da página (junções estreitas, sem colunas grandes como `plugin_output`); depois o detalhe desses ids com `id = ANY(...)`. Aqui o detalhe custou 28 ms.
- **Evite ordenar o conjunto todo para devolver 500 linhas.** Ordenar 1M por uma expressão `CASE` custou 1,2 s. Percorrer faixa a faixa, pelo índice da data, até encher a página custou 0,4 s.
- **`NOT IN (subselect)` impede o paralelismo.** Troque por `NOT EXISTS`: o filtro `exclude_defender` baixou de 5,1 s para 2,6 s. Atenção à diferença com `NULL`.
- **Nunca envie listas enormes como parâmetro.** Filtrar por categoria com `= ANY(250 000 hostnames)` demorava 30 a 50 s por consulta. Resolva a categoria no SQL com `EXISTS` sobre a chave do ativo.
- **Agregue no SQL, não em Python.** Trazer 1M de linhas para somar por dia custou 31 s; `GROUP BY` no SQL, 2,3 s.
- **Índices parciais e de cobertura para o caso comum.** Um índice só sobre as linhas resolvidas, já ordenado pela data, baixou a lista de resolvidas de 2,0 s para 0,6 s. Crie índices a partir do `EXPLAIN`, não por palpite.
- **`COUNT(DISTINCT)` só quando há duplicados reais.** Com junções 1-para-1, `COUNT(*)` é equivalente e mais barato.
- **Chaves imutáveis na linha, dados vivos na junção.** O que nunca muda (cliente de um host) pode viver desnormalizado; o que muda (host ativo) lê-se ao vivo, para não manter estado duplicado.

## 4. Pré-agregação: escolha a ferramenta certa

| Situação | Ferramenta | Compromisso |
|---|---|---|
| Contagem simples por entidade, dados mudam só em importações | Vista materializada (com índice único e `REFRESH ... CONCURRENTLY`) | Atraso até ao refresh; refresh de 12 s com 1M de hosts |
| Agregados complexos (KPIs, médias, regex, `COUNT(DISTINCT)`) | Cache partilhada na BD (chave → JSON) | Primeiro cálculo a frio |
| Contagem exata e sempre atual | Triggers sobre contadores | Escritas mais lentas, mais código na BD |
| Aproximado serve | Estimativa do planner | Imprecisa |
| Lista paginada ou parâmetros livres | Nenhuma: índices, menos colunas, cursor | |
| Dados que a API escreve a toda a hora | Nenhuma | Ficaria desatualizada |

Regras:

- Uma vista materializada só serve se for exata para os parâmetros do endpoint. Resumos com janelas de data arbitrárias, ou `COUNT(DISTINCT)` entre hosts, **não** se somam a partir de uma vista por host.
- Verifique a igualdade de resultados entre a vista e a consulta completa (aqui: 771 424 nos dois casos).
- Mantenha um caminho de recurso: se a vista não existir, use a consulta completa.

## 5. Cache

- **Cache em memória é por processo.** Com 5 workers, cada um tem a sua, e a maioria dos pedidos apanha-a vazia. Use uma cache partilhada para resumos caros.
- **Stale-while-revalidate:** sirva o valor guardado e renove em segundo plano, com um único renovador (lock consultivo). Acima de uma idade máxima, calcule na hora.
- **A chave vem da assinatura da função**, não dos argumentos tal como chegam: `f(c)`, `f(c, False)` e `f(c, exclude_defender=False)` têm de dar a mesma chave. Uma chave por `repr` dos argumentos deixou o pré-aquecimento inútil.
- **Só guarde o que volta idêntico** da serialização (sem `Decimal`, tuplos ou chaves não-texto).
- **Invalide quando o dado muda** (importação, estado de um ativo) e **pré-aqueça** em segundo plano, uma consulta de cada vez, com pausa, para não competir com os utilizadores. Depois do pré-aquecimento, o primeiro pedido a KPIs passou de 14 s para 0,9 s.
- **A cache esconde defeitos.** Meça sempre também com a cache vazia.

## 6. Aplicação

- **Paralelize consultas independentes dentro de um pedido** (lista e total, as várias parcelas de um dashboard) com threads, uma ligação cada. O pedido passa a custar o da consulta mais lenta, e não a soma. Respeite o tamanho do pool de ligações.
- **Serialize JSON sem o `jsonable_encoder`** em respostas grandes: 134 ms contra 21 ms para 500 linhas × 55 colunas, com o mesmo resultado. É CPU puro e pesa num servidor pequeno.
- **Devolva menos colunas por omissão** em listas. Campos grandes (`plugin_output`) pertencem ao detalhe.
- **Workers dinâmicos:** `2 × CPUs + 1`, limitado pela memória disponível (~200 MB por worker) e por um teto, com sobreposição por variável de ambiente. Mais workers aumentam a concorrência, não baixam a latência de um pedido.
- **Cada worker abre as suas ligações à BD.** Some pools × workers e compare com `max_connections` antes de subir os workers.
- **Configuração única.** Um nome de BD fixo no código (`/asset_manager`) fez endpoints ORM lerem outra BD que os restantes, e invalidou medições. Leia sempre a configuração.

## 7. Testes de carga sem partir a base de dados

- **Uma BD de teste separada**, com limites próprios: `ALTER DATABASE ... SET statement_timeout`, `work_mem`, `max_parallel_workers_per_gather`, `temp_file_limit`, `idle_in_transaction_session_timeout`. Um pedido preso corta-se aos 30 s em vez de pendurar o servidor.
- **Rampa gradual** (1, 2, 4, 8, 12 utilizadores) com travões: aborte se o servidor de BD reiniciar, se as ligações passarem de um limiar, ou se os erros passarem de 20%.
- **Um pedido de cada vez** quando está a diagnosticar; concorrência só depois.
- **Varie os parâmetros** (`skip`, filtros) para não viver só da cache.
- **O cliente de teste também falha.** Ligações keep-alive fechadas pelo servidor davam falsos erros; reabra e repita uma vez.
- **Cuidado com servidores partilhados.** Um pedido pesado numa BD partilhada pode afetar outras. Peça limites de memória e meça num servidor isolado sempre que possível. Uma queda do Postgres coincidiu aqui com um pedido pesado; a causa não ficou confirmada.

## 8. Operação e entrega

- **Migrações versionadas** (Alembic): estrutura, índices e vistas em ficheiros ordenados, aplicadas pelo pacote. Corrê-las à mão numa BD de teste deixa-a fora do controlo de versões.
- **Operações de leitura não escrevem.** Um `GET /sync_category` que atualiza dados é uma armadilha para quem testa.
- **Endpoints de manutenção protegidos e idempotentes:** só administrador, um de cada vez (409 se já houver um em curso), registo de quem chamou.
- **Documente a API:** subgrupos no Swagger (um grupo com 25 endpoints deixa de ser legível), descrições de parâmetros, e o cursor explicado onde se usa.
- **Teste o que mudou:** equivalência antigo/novo, casos limite (nulos, cursor inválido, página curta), e mantenha o caminho de recurso testado.

## Lista de verificação

1. Medi no servidor, com a cache vazia e depois com cache?
2. O resultado novo é idêntico ao antigo?
3. A lista tem limite máximo e cursor?
4. O total é opcional?
5. Li o `EXPLAIN` e não há `Seq Scan` nem ordenação do conjunto todo?
6. Há listas ou parâmetros enormes a viajar para a BD?
7. Os agregados caros estão em cache partilhada, com invalidação e pré-aquecimento?
8. As consultas independentes correm em paralelo?
9. Contei ligações: workers × pools ≤ `max_connections`?
10. Testei carga com limites e travões numa BD descartável?
