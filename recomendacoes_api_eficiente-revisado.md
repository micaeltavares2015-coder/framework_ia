# Recomendações para construir uma API eficaz e eficiente

Lições tiradas da otimização desta API com 1 milhão de linhas por tabela (PostgreSQL, FastAPI, 2 CPUs no servidor da API). Os números são medições reais nesse cenário; onde algo não foi verificado, diz-se. Não devem ser tratados como garantias universais de desempenho.

> **Âmbito e classificação:** este documento complementa o [Plano de Testes da API](TEST_PLAN-revisado.md) e o [Plano de Testes de Segurança](security-test-plan-revisado.md). Cada recomendação é classificada como **OBRIGATÓRIA**, **RECOMENDADA** ou **OPCIONAL**. A classificação indica a regra de engenharia aprovada para os projetos abrangidos; opções condicionais só se aplicam quando a arquitetura/endpoint as justificar.

### Significado das classificações

- **OBRIGATÓRIA** — critério que deve ser cumprido nos endpoints/componentes a que se aplica.
- **RECOMENDADA** — aplicar quando a medição, arquitetura ou perfil de utilização demonstrar benefício.
- **OPCIONAL** — alternativa ou otimização específica, a adotar apenas quando existir justificação técnica.

## 1. Meça antes de otimizar

- **[OBRIGATÓRIA]** **Meça onde está o tempo.** Um endpoint "lento" pode ser a query, a serialização, a rede ou a fila de pedidos. Aqui, uma página de 500 linhas custava 0,1 s no servidor e 2 a 5 s medida de fora: o resto era o download de 800 KB.
- **[OBRIGATÓRIA]** **Meça no sítio certo.** Testes de carga feitos de um portátil medem o portátil. Corra-os perto do servidor, ou meça `localhost` no servidor.
- **[OBRIGATÓRIA]** **Separe primeiro-pedido de pedidos seguintes.** A cache esconde o custo real. Esvazie-a antes de medir o pior caso.
- **[OBRIGATÓRIA]** **Use `EXPLAIN (ANALYZE, BUFFERS)`** nas consultas relevantes e analise scans, sorts, joins, estimativas e I/O. Um `Seq Scan` não é automaticamente um defeito: deve ser avaliado face à seletividade, estatísticas e volume devolvido.
- **[OBRIGATÓRIA]** **Compare antigo e novo na mesma sessão**, intercalados, e confirme que os resultados são idênticos antes de comparar tempos. A BD partilhada oscila.
- **[OBRIGATÓRIA]** **Dados sintéticos têm de parecer reais.** Resolvidas sem data de resolução esconderam o problema da ordenação. Um host com uma só vulnerabilidade esconde o ganho dos agregados por host.

## 2. Paginação

- **[OBRIGATÓRIA] Limite máximo por lista.** Todas as listas têm um limite máximo por endpoint; valores acima do limite são rejeitados com HTTP 422. Sem limite, um endpoint devolveu 160 MB em 179 s no cenário medido.
- **[OBRIGATÓRIA] Paginação exclusivamente por cursor/keyset.** `OFFSET`/`skip` é removido do contrato dos endpoints abrangidos. A medição histórica de `skip=60000` (0,93 s) face ao cursor (0,20 s) serve como evidência comparativa, não como suporte a manter OFFSET.
- **[OBRIGATÓRIA] Cursor estável.** O cursor representa a chave de ordenação da última linha (por exemplo `(data, id)`). Pedir `limit + 1` linhas para determinar se existem mais resultados e devolver `next_cursor` (nulo na última página).
- **[OBRIGATÓRIA] Ordenação total.** Terminar sempre com uma chave única (`id`). Com `NULLS LAST`, tratar explicitamente o ramo dos nulos para que a paginação não perca nem duplique registos.
- **[OBRIGATÓRIA] Cursor opaco e validado.** O cursor pode ser codificado (por exemplo, base64 de JSON), mas não deve ser manipulável pelo cliente sem validação. Cursor inválido devolve HTTP 400. Parâmetros `offset`/`skip` não são aceites.
- **[OBRIGATÓRIA] COUNT opcional com compatibilidade por omissão.** Por omissão, `include_count=true` e a resposta inclui `total_count`. Quando `include_count=false`, não executar COUNT, omitir `total_count` e devolver `has_more`/`next_cursor`. Um COUNT com junções sobre 770 mil linhas custou 1,5 a 2,5 s no cenário medido.


## 3. Consultas SQL

- **[RECOMENDADA]** **Duas fases em listas largas.** Primeiro só os ids da página (junções estreitas, sem colunas grandes como `plugin_output`); depois o detalhe desses ids com `id = ANY(...)`. Aqui o detalhe custou 28 ms.
- **[RECOMENDADA]** **Evite ordenar o conjunto todo para devolver 500 linhas.** Ordenar 1M por uma expressão `CASE` custou 1,2 s. Percorrer faixa a faixa, pelo índice da data, até encher a página custou 0,4 s.
- **[RECOMENDADA]** **`NOT IN (subselect)` impede o paralelismo.** Troque por `NOT EXISTS`: o filtro `exclude_defender` baixou de 5,1 s para 2,6 s. Atenção à diferença com `NULL`.
- **[OBRIGATÓRIA]** **Nunca envie listas enormes como parâmetro.** Filtrar por categoria com `= ANY(250 000 hostnames)` demorava 30 a 50 s por consulta. Resolva a categoria no SQL com `EXISTS` sobre a chave do ativo.
- **[RECOMENDADA]** **Faça agregações de grandes volumes no SQL quando os dados já estão na BD.** Trazer 1M de linhas para somar por dia custou 31 s; `GROUP BY` no SQL, 2,3 s. Confirmar equivalência antes de substituir o cálculo existente.
- **[RECOMENDADA]** **Índices parciais e de cobertura para o caso comum.** Um índice só sobre as linhas resolvidas, já ordenado pela data, baixou a lista de resolvidas de 2,0 s para 0,6 s. Crie índices a partir do `EXPLAIN`, não por palpite.
- **[OBRIGATÓRIA]** **`COUNT(DISTINCT)` só quando há duplicados reais.** Com junções 1-para-1, `COUNT(*)` é equivalente e mais barato.
- **[RECOMENDADA]** **Chaves imutáveis na linha, dados vivos na junção.** O que nunca muda (cliente de um host) pode viver desnormalizado; o que muda (host ativo) lê-se ao vivo, para não manter estado duplicado.

## 4. Pré-agregação: escolha a ferramenta certa

| Situação | Ferramenta | Compromisso | Classificação |
|---|---|---|
| Contagem simples por entidade, dados mudam só em importações | Vista materializada (com índice único e `REFRESH ... CONCURRENTLY`) | Atraso até ao refresh; refresh de 12 s com 1M de hosts | **OPCIONAL** |
| Agregados complexos (KPIs, médias, regex, `COUNT(DISTINCT)`) | Cache partilhada na BD (chave → JSON) | Primeiro cálculo a frio | **RECOMENDADA** |
| Contagem exata e sempre atual | Triggers sobre contadores | Escritas mais lentas, mais código na BD | **OPCIONAL** |
| Aproximado serve | Estimativa do planner | Imprecisa | **OPCIONAL** |
| Lista paginada ou parâmetros livres | Nenhuma: índices, menos colunas, cursor | | **OBRIGATÓRIA** |
| Dados que a API escreve a toda a hora | Nenhuma | Ficaria desatualizada | **RECOMENDADA** |

Regras:

- **[OBRIGATÓRIA]** Uma vista materializada só serve se for exata para os parâmetros do endpoint. Resumos com janelas de data arbitrárias, ou `COUNT(DISTINCT)` entre hosts, **não** se somam a partir de uma vista por host.
- **[OBRIGATÓRIA]** Verifique a igualdade de resultados entre a vista e a consulta completa (aqui: 771 424 nos dois casos).
- **[OBRIGATÓRIA]** Mantenha um caminho de recurso: se a vista não existir, use a consulta completa.


## 5. Cache

- **[RECOMENDADA]** **Cache em memória é por processo.** Com 5 workers, cada um tem a sua, e a maioria dos pedidos apanha-a vazia. Use uma cache partilhada para resumos caros.
- **[OPCIONAL]** **Stale-while-revalidate:** sirva o valor guardado e renove em segundo plano, com um único renovador (lock consultivo). Acima de uma idade máxima, calcule na hora.
- **[OBRIGATÓRIA]** **A chave vem da assinatura da função**, não dos argumentos tal como chegam: `f(c)`, `f(c, False)` e `f(c, exclude_defender=False)` têm de dar a mesma chave. Uma chave por `repr` dos argumentos deixou o pré-aquecimento inútil.
- **[OBRIGATÓRIA]** **Só guarde o que volta idêntico** da serialização (sem `Decimal`, tuplos ou chaves não-texto).
- **[OBRIGATÓRIA, se existir cache]** **Invalide quando o dado muda** (importação, estado de um ativo), para não servir resultados obsoletos fora do SLA definido.
- **[RECOMENDADA, se aplicável]** **Pré-aqueça** em segundo plano, uma consulta de cada vez e com pausa, para não competir com os utilizadores. No cenário medido, o primeiro pedido a KPIs passou de 14 s para 0,9 s após pré-aquecimento.
- **[OBRIGATÓRIA]** **A cache esconde defeitos.** Meça sempre também com a cache vazia.

## 6. Aplicação

- **[RECOMENDADA]** **Paralelize consultas independentes dentro de um pedido** (lista e total, as várias parcelas de um dashboard) com threads, uma ligação cada. O pedido passa a custar o da consulta mais lenta, e não a soma. Respeite o tamanho do pool de ligações.
- **[RECOMENDADA]** **Serialize JSON sem o `jsonable_encoder`** em respostas grandes: 134 ms contra 21 ms para 500 linhas × 55 colunas, com o mesmo resultado. É CPU puro e pesa num servidor pequeno.
- **[OBRIGATÓRIA]** **Devolva menos colunas por omissão** em listas. Campos grandes (`plugin_output`) pertencem ao detalhe.
- **[RECOMENDADA]** **Workers dinâmicos:** `2 × CPUs + 1`, limitado pela memória disponível (~200 MB por worker) e por um teto, com sobreposição por variável de ambiente. Mais workers aumentam a concorrência, não baixam a latência de um pedido.
- **[OBRIGATÓRIA]** **Cada worker abre as suas ligações à BD.** Some pools × workers e compare com `max_connections` antes de subir os workers.
- **[OBRIGATÓRIA]** **Configuração única.** Um nome de BD fixo no código (`/asset_manager`) fez endpoints ORM lerem outra BD que os restantes, e invalidou medições. Leia sempre a configuração.

## 7. Testes de carga sem partir a base de dados

- **[OBRIGATÓRIA]** **Uma BD de teste separada**, com limites próprios: `ALTER DATABASE ... SET statement_timeout`, `work_mem`, `max_parallel_workers_per_gather`, `temp_file_limit`, `idle_in_transaction_session_timeout`. Um pedido preso corta-se aos 30 s em vez de pendurar o servidor.
- **[OBRIGATÓRIA]** **Rampa gradual** (1, 2, 4, 8, 12 utilizadores) com travões: aborte se o servidor de BD reiniciar, se as ligações passarem de um limiar, ou se os erros passarem de 20%.
- **[RECOMENDADA]** **Um pedido de cada vez** quando está a diagnosticar; concorrência só depois.
- **[OBRIGATÓRIA]** **Varie os parâmetros** (cursores, filtros, ordenação e `include_count`) para não medir apenas cache quente.
- **[RECOMENDADA]** **O cliente de teste também falha.** Ligações keep-alive fechadas pelo servidor davam falsos erros; reabra e repita uma vez.
- **[OBRIGATÓRIA]** **Não executar testes de carga em bases de dados partilhadas.** Um pedido pesado pode afetar outros serviços. Utilizar uma BD/ambiente de teste isolado com limites de recursos. No cenário medido, uma queda do Postgres coincidiu com um pedido pesado, mas a causa não ficou confirmada.

## 8. Operação e entrega

- **[OBRIGATÓRIA]** **Migrações versionadas com Alembic em projetos Python com base de dados:** estrutura, índices e vistas em ficheiros ordenados, aplicadas pelo processo de entrega. Testar upgrades, compatibilidade, índices e vistas numa BD descartável; evitar alterações manuais fora do controlo de versões.
- **[OBRIGATÓRIA]** **Operações de leitura não escrevem.** Um `GET /sync_category` que atualiza dados é uma armadilha para quem testa.
- **[OBRIGATÓRIA]** **Endpoints de manutenção protegidos e idempotentes:** só administrador, um de cada vez (409 se já houver um em curso), registo de quem chamou.
- **[RECOMENDADA]** **Documente a API:** subgrupos no Swagger (um grupo com 25 endpoints deixa de ser legível), descrições de parâmetros, e o cursor explicado onde se usa.
- **[OBRIGATÓRIA]** **Teste o que mudou:** equivalência antigo/novo, casos limite (nulos, cursor inválido, página curta), e mantenha o caminho de recurso testado.

## 9. Requisitos de validação e referências cruzadas

- **[OBRIGATÓRIA] Cenário de desempenho:** validar os endpoints relevantes com 1 milhão de registos por tabela relevante, em base de dados de teste isolada e com dados sintéticos representativos.
- **[OBRIGATÓRIA] Segurança de carga:** utilizar rampa gradual, limites de recursos e condições automáticas de interrupção; não executar stress em produção sem autorização específica.
- **[OBRIGATÓRIA] Contrato de paginação:** cursor/keyset exclusivamente; sem `OFFSET`/`skip`; limite máximo por endpoint; cursor opaco, validado e ordenação estável.
- **[OBRIGATÓRIA] Compatibilidade do COUNT:** `include_count=true` por omissão; `include_count=false` omite `total_count` e usa `has_more`/`next_cursor`.
- **[OBRIGATÓRIA] Semântica HTTP:** GET é apenas leitura; alterações usam métodos de escrita apropriados (PATCH para alterações parciais).
- **[OBRIGATÓRIA] Migrações:** em APIs Python com base de dados, usar Alembic e testar migrações, índices e vistas.
- **[RECOMENDADA] Referência funcional:** os testes concretos destes requisitos estão em [TEST_PLAN-revisado.md](TEST_PLAN-revisado.md), fases 19–22.
- **[RECOMENDADA] Referência de segurança:** os testes de autenticação, autorização, exposição e abuso estão em [security-test-plan-revisado.md](security-test-plan-revisado.md).


## Lista de verificação

1. Medi no servidor, com a cache vazia e depois com cache quente?
2. O resultado otimizado é idêntico ao resultado de referência?
3. Todas as listas têm limite máximo e paginação exclusivamente por cursor?
4. `include_count=true` mantém o total por omissão e `include_count=false` evita o COUNT?
5. Li o `EXPLAIN (ANALYZE, BUFFERS)` e justifiquei scans, sorts e joins com base nos dados e índices?
6. Evitei enviar listas enormes de parâmetros para a BD?
7. Os agregados/cache têm equivalência, invalidação, idade máxima e fallback testados?
8. As consultas independentes só são paralelizadas quando a medição justifica e o pool suporta?
9. Contei ligações: workers × pools ≤ `max_connections`, com margem?
10. Testei 1 milhão de registos numa BD isolada, com rampa gradual e travões automáticos?
11. Testei migrações Alembic, índices e vistas numa BD descartável?
12. Confirmei que GET não escreve e que as operações de alteração usam PATCH ou outro método de escrita apropriado?
