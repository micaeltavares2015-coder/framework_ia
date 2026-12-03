# Plano de Teste de Segurança — Asset Manager API

> Metodologia: **Ars0n Security** (https://ars0nsecurity.com/pages/methodology)
> Estruturado nas 4 fases: Infrastructure & DevOps · Core Application · Database Operations · Creative Application.

> **Alinhamento documental:** este plano é complementar ao [Plano de Testes da API](TEST_PLAN-revisado.md) e às [Recomendações para construir uma API eficaz e eficiente](recomendacoes_api_eficiente-revisado.md). Os testes funcionais, de paginação, desempenho, cache, SQL e migrações estão detalhados no `TEST_PLAN.md`; este documento mantém o foco nos controlos de segurança.

---

## 0. Cabeçalho

| Campo | Valor |
|-------|-------|
| **Alvo** | `http://172.19.180.90:8000` (FastAPI / gunicorn 4 workers, bind `0.0.0.0:8000`) |
| **Âmbito** | API / aplicação. Fases 2–4 e os itens da Fase 1 que tocam o serviço HTTP. |
| **Fora de âmbito** | Infra de backend (Keycloak `:8080`, Postgres `:5432`, Elasticsearch, RT) — apenas referenciada, **não atacada**. Sem testes destrutivos em produção sem janela acordada. |
| **Autorização** | Teste autorizado pelo dono da aplicação. |
| **Tipo de teste** | Grey-box (com acesso ao código-fonte e credenciais de teste). |

### Pré-requisitos

- **3 contas de teste**:
  - `userA` — acesso ao cliente **`vsw`**.
  - `userB` — acesso ao cliente **`vwsoc`**.
  - `userNone` — autenticável mas **sem permissões** (para RBAC/IDOR).
- **Matriz de autenticação por endpoint — PENDENTE:** confirmar se cada endpoint utiliza Basic, Bearer/Keycloak ou ambos. Não assumir que os dois mecanismos estão ativos em toda a API.

| Endpoint | Método | Mecanismo | Perfil / permissões | Estado |
|---|---|---|---|---|
| `[PATH_1]` | `[MÉTODO]` | `[BASIC / BEARER / AMBOS]` | `[ROLE / SCOPE]` | `[A CONFIRMAR]` |
| `[PATH_2]` | `[MÉTODO]` | `[MECANISMO]` | `[ROLE / SCOPE]` | `[A CONFIRMAR]` |
- Preparar as credenciais e tokens correspondentes apenas depois de confirmar a matriz de autenticação. Não inserir segredos neste documento.
- Os testes JWT (F2-03/F2-04) só se aplicam aos endpoints que aceitam Bearer. Os testes de brute force Basic (F4-04) só se aplicam se existir autenticação Basic.
- **Ferramentas**: `curl`, Burp Suite ou OWASP ZAP, `jwt_tool` (se Bearer estiver ativo), `ffuf` e ferramentas de carga em ambiente isolado.

### Severidade

`CRITICAL` · `HIGH` · `MEDIUM` · `LOW` · `INFO`

### Formato dos casos

Cada caso usa: **ID** · Objetivo · Passos · Payload exemplo · **PASS** (esperado) · **FAIL** (indício de vulnerabilidade) · Severidade.

---

## 1. Fase 1 — Infrastructure & DevOps (subset HTTP)

### F1-01 · Host Header Poisoning
- **Objetivo**: Verificar se o `Host`/`X-Forwarded-Host` influencia geração de URLs, redirecionamentos ou cache.
- **Passos**: Enviar pedido com `Host` falso a um endpoint que devolva URLs absolutas; repetir com `X-Forwarded-Host`.
- **Payload**:
  ```
  curl -i http://172.19.180.90:8000/openapi.json -H "Host: evil.test"
  curl -i http://172.19.180.90:8000/openapi.json -H "X-Forwarded-Host: evil.test"
  ```
- **PASS**: Host não refletido em URLs/respostas; `servers` do OpenAPI fixo.
- **FAIL**: `evil.test` aparece em links, redirects ou cache.
- **Severidade**: MEDIUM

### F1-02 · Hop-by-Hop / Connection Header Abuse
- **Objetivo**: Forçar o proxy/worker a remover cabeçalhos de segurança ou auth.
- **Passos**: Enviar `Connection: Authorization` (ou outro header) e observar se o backend ignora o header listado.
- **Payload**: `curl -i URL -H "Connection: close, Authorization" -H "<AUTH_HEADER>"`
- **PASS**: Auth continua a ser avaliada.
- **FAIL**: Auth ignorada (acesso sem token).
- **Severidade**: HIGH

### F1-03 · IP Spoofing via X-Forwarded-For
- **Objetivo**: Determinar se `X-Forwarded-For`/`X-Real-IP` é confiado para decisões (logging, futuras allowlists, rate limit).
- **Payload**: `curl -i URL -H "X-Forwarded-For: 127.0.0.1"`
- **PASS**: IP do cliente derivado da ligação TCP real.
- **FAIL**: Header confiado para controlo de acesso.
- **Severidade**: MEDIUM

### F1-04 · HTTP Request Smuggling / H2C (verificação)
- **Objetivo**: Desincronizar gunicorn/uvicorn com `Content-Length`/`Transfer-Encoding` conflituosos.
- **Passos**: Usar Burp "HTTP Request Smuggler"; testar upgrade H2C.
- **PASS**: Pedidos malformados rejeitados (400).
- **FAIL**: Dessincronização / smuggling confirmado.
- **Severidade**: HIGH *(baixa probabilidade com uvicorn — documentar resultado)*

### F1-05 · Exposição da superfície / Info Disclosure
- **Objetivo**: Confirmar que a documentação e os endpoints de diagnóstico respeitam a política definida para cada ambiente.
- **Política aprovada**: desenvolvimento e staging permitem acesso controlado; produção mantém a documentação restrita ou desativada.
- **Passos**: em desenvolvimento e staging, testar sem autenticação e com uma conta autorizada; em produção, confirmar que utilizadores não autorizados não acedem a `/docs`, `/redoc` ou `/openapi.json`.
- **Payload**: `curl -i <API>/openapi.json` e repetir com o mecanismo de autenticação efetivamente configurado para o endpoint.
- **Referência**: regras de acesso em [src/rbac.py](../src/rbac.py), a confirmar por ambiente.
- **PASS**: acesso controlado em desenvolvimento/staging e acesso restrito ou desativado em produção.
- **FAIL**: documentação acessível a utilizadores não autorizados ou política igual em todos os ambientes sem aprovação.
- **Severidade**: LOW/INFO

### F1-06 · Ausência de TLS
- **Objetivo**: Confirmar se o tráfego entre clientes e a API está protegido por TLS.
- **Referência**: [ficheiro de unit referenciado](../deb/systemd/amanager_api.service) — configuração observada com `--bind 0.0.0.0:8000`, sem TLS. A unit efetivamente instalada e o seu nome permanecem **por confirmar** (ver divergência com `TEST_PLAN-revisado.md`).
- **PASS**: TLS válido na entrada da API e encaminhamento interno protegido conforme a arquitetura aprovada.
- **FAIL**: credenciais ou tokens podem circular em claro na rede.
- **Severidade**: HIGH

---

## 2. Fase 2 — Core Application Testing

### F2-01 · CORS Wildcard *(pré-confirmado por code review)*
- **Objetivo**: Provar política CORS permissiva.
- **Referência**: [src/api/app.py](../src/api/app.py) — `allow_origins=["*"]`, `allow_methods=["*"]`, `allow_headers=["*"]`.
- **Payload**:
  ```
  curl -i http://172.19.180.90:8000/api/categories/system \
    -H "Origin: https://evil.test"
  ```
- **PASS**: `Access-Control-Allow-Origin` restrito a lista de origens conhecidas.
- **FAIL**: `*` ou reflexão do `Origin`; pior se combinado com `Allow-Credentials: true`.
- **Severidade**: HIGH

### F2-02 · Missing Security Headers
- **Objetivo**: Verificar ausência de cabeçalhos de defesa.
- **Passos**: Inspecionar resposta a qualquer endpoint.
- **PASS**: Presentes `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Strict-Transport-Security`, `Content-Security-Policy`.
- **FAIL**: Ausentes (estado atual).
- **Severidade**: LOW

### F2-03 · JWT — `aud` não verificado *(aplicável apenas se o endpoint aceitar Bearer)*
- **Objetivo**: Explorar `verify_aud=False`.
- **Referência**: [src/api/middleware.py](../src/api/middleware.py).
- **Passos**: Apresentar token válido emitido para outro `aud`/cliente Keycloak.
- **Payload**: `curl -i URL -H "Authorization: Bearer <TOKEN_DE_TESTE_DE_OUTRO_CLIENT>"`
- **PASS**: Token rejeitado se `aud` não corresponder.
- **FAIL**: Token aceite (estado atual com `verify_aud=False`).
- **Severidade**: HIGH

### F2-04 · JWT — `alg:none` e assinatura adulterada *(aplicável apenas se o endpoint aceitar Bearer)*
- **Objetivo**: Confirmar que a assinatura é sempre verificada via JWKS.
- **Passos**: Com `jwt_tool`, gerar variantes `alg:none`, HS256-com-chave-pública, payload alterado (`roles`/`sub`).
- **Payload**: `jwt_tool <token> -X a` (alg none), `-X k` (key confusion), `-T` (tamper).
- **PASS**: Todas rejeitadas (401).
- **FAIL**: Qualquer variante aceite → forja de identidade/privilégios.
- **Severidade**: CRITICAL

### F2-05 · JWT — Reuso após revogação (cache 300s) *(aplicável apenas se o endpoint aceitar Bearer)*
- **Objetivo**: Medir janela de cache de tokens.
- **Referência**: cache de validação ~300s em [src/api/middleware.py](../src/api/middleware.py).
- **Passos**: Revogar/expirar sessão no Keycloak e tentar reutilizar o token dentro de 5 min.
- **PASS**: Janela aceitável e documentada.
- **FAIL**: Token revogado continua válido por tempo excessivo.
- **Severidade**: MEDIUM

### F2-06 · Command / Code Injection (nmap)
- **Objetivo**: Confirmar que `table_name` e args de subprocesso não são alcançáveis por input do utilizador.
- **Referência**: [src/nmap.py:100](../src/nmap.py) — `table_name` hardcoded.
- **Passos**: Rastrear se algum parâmetro de endpoint chega a `collect_data`/inserção dinâmica.
- **PASS**: `table_name` fixo, sem caminho a partir de input HTTP.
- **FAIL**: Input controla nome de tabela/comando.
- **Severidade**: CRITICAL (se alcançável)

### F2-07 · SSRF
- **Objetivo**: Verificar se algum input controla destinos de fetch (Zabbix/Elastic/RT).
- **Passos**: Procurar parâmetros que sejam usados como URL/host em pedidos saintes; tentar redirecionar para `169.254.169.254`/interno.
- **PASS**: Destinos fixos da config, não influenciáveis.
- **FAIL**: Input do utilizador altera destino do pedido sainte.
- **Severidade**: HIGH

### F2-08 · Path Traversal / acesso a ficheiros
- **Objetivo**: Testar `index`, `hostname`, `client_name` que cheguem a leituras de ficheiro ou índices ES.
- **Payload**:
  ```
  curl -i "http://172.19.180.90:8000/index_pattern_field/..%2f..%2fetc%2fpasswd" -H "<AUTH_HEADER>"
  ```
- **PASS**: 404/400, sem leitura fora do esperado.
- **FAIL**: Conteúdo de ficheiro/índice arbitrário devolvido.
- **Severidade**: HIGH

---

## 3. Fase 3 — Database Operation Testing

### F3-01 · SQL Injection (confirmatório)
- **Objetivo**: Validar dinamicamente que as queries são parametrizadas (code review não encontrou SQLi).
- **Pré-condição**: usar base de dados de teste isolada e executar os casos time-based individualmente, sem concorrência; não utilizar em produção.
- **Alvos** (sem validação de formato): query params `search`, `Category`, `sources`, `start_date`, `end_date`; path params `hostname`, `client_name` (comparados via `ILIKE`).
- **Payloads**:
  ```
  curl -i "http://172.19.180.90:8000/hosts/vsw?search=' OR '1'='1" -H "<AUTH_HEADER>"
  curl -i "http://172.19.180.90:8000/hosts/vsw?search=';SELECT pg_sleep(5)--" -H "<AUTH_HEADER>"   # time-based
  curl -i "http://172.19.180.90:8000/asset-stats/vsw?start_date=2026-01-01' OR 1=1--" -H "<AUTH_HEADER>"
  ```
- **PASS**: Sem diferença de tempo/comportamento; input tratado como literal.
- **FAIL**: Atraso de 5s (time-based) ou erro SQL / dados extra.
- **Severidade**: CRITICAL (se confirmado)

### F3-02 · NoSQL / Elasticsearch Injection
- **Objetivo**: Inputs que chegam a queries ES (index patterns, `/logs/{asset_id}`).
- **Payloads**: caracteres de query DSL/Lucene (`*`, `:`, `{`, `OR`) nos parâmetros relevantes.
- **PASS**: Input escapado/validado.
- **FAIL**: Manipulação da query ES (devolve dados fora do escopo).
- **Severidade**: HIGH

### F3-03 · DoS por queries pesadas
- **Objetivo**: Explorar carregamento de grandes conjuntos em memória.
- **Pré-condição**: executar apenas em ambiente de teste isolado, com limites de recursos e timeouts configurados; começar por um pedido controlado.
- **Referência**: `get_category_stats` chama `list_client_assets_json(client, 10000, 0)` em [src/api/asset_manager.py](../src/api/asset_manager.py).
- **Alvos**: `/api/clients/{client}/categories/stats`, `/api/clients/{client}/assets-by-category` com `per_category` extremo.
- **Payloads**:
  ```
  time curl -s "http://172.19.180.90:8000/api/clients/vsw/categories/stats" -H "<AUTH_HEADER>" -o /dev/null
  curl -i "http://172.19.180.90:8000/api/clients/vsw/assets-by-category?page=1&per_category=999999" -H "<AUTH_HEADER>"
  ```
- **PASS**: Tempo estável; limites aplicados server-side.
- **FAIL**: Latência cresce muito / consumo de memória elevado / timeout.
- **Severidade**: MEDIUM

### F3-04 · Information Disclosure por erro
- **Objetivo**: Provocar erros e detetar fuga de SQL/paths internos.
- **Referência**: `detail=f"Erro ao buscar assets: {str(e)}"` e `detail=str(e)` em [src/api/agent_control.py](../src/api/agent_control.py); `traceback.print_exc()` em [src/api/middleware.py](../src/api/middleware.py).
- **Payloads**:
  ```
  curl -i "http://172.19.180.90:8000/logs/not-an-int" -H "<AUTH_HEADER>"
  curl -i "http://172.19.180.90:8000/storage/99999999" -H "<AUTH_HEADER>"
  ```
- **PASS**: Erro genérico (`{"detail":"Internal error"}`), sem stack/SQL.
- **FAIL**: Resposta inclui mensagem de exceção, SQL, ou caminho `/usr/bin/asset_manager/...`.
- **Severidade**: MEDIUM

---

## 4. Fase 4 — Creative Application Testing *(prioridade alta)*

### F4-01 · IDOR / Cross-tenant
- **Objetivo**: Aceder a dados de outro cliente manipulando identificadores.
- **Política de resposta aprovada**: HTTP 403 quando a operação é proibida; HTTP 404 quando a política pretende ocultar a existência do recurso. HTTP 204 não deve ser utilizado como resposta genérica para uma operação recusada.
- **Referência**: `asset_belongs_to_client` / `asset_id_belongs_to_client` em [src/db_ac.py:986](../src/db_ac.py) e [src/db_ac.py:1001](../src/db_ac.py).
- **Passos**: Autenticado como `userA` (cliente `vsw`), variar `client_name`/`client_id`/`asset_id`/`hostname` para recursos de `vwsoc`.
- **Alvos**: `/assets/{client}/{id}`, `/logs/{asset_id}`, `/storage/{client_id}`, `/events/{client_id}`, `/search/{host}/{client}`, `/clients/{client_name}/vulnerabilities`.
- **Payload**:
  ```
  # userA (vsw) a pedir asset/logs de vwsoc
  curl -i "http://172.19.180.90:8000/logs/<asset_id_de_vwsoc>" -H "<AUTH_HEADER_USER_A>"
  curl -i "http://172.19.180.90:8000/storage/<client_id_vwsoc>" -H "<AUTH_HEADER_USER_A>"
  ```
- **PASS**: 403/404.
- **FAIL**: Devolve dados de `vwsoc`.
- **Severidade**: CRITICAL

### F4-02 · RBAC Bypass / Insufficient Access Control
- **Objetivo**: Conta sem permissão executar `write`/`delete`/`admin`.
- **Referência**: enforcement em [src/api/middleware.py](../src/api/middleware.py) (scoping por `client`, ~L451-453); dependência `rbac.require()` em [src/api/rbac_api.py](../src/api/rbac_api.py).
- **Passos**: Como `userNone`, tentar POST/PUT/DELETE em categorias, RBAC, classificação.
- **Payload**:
  ```
  curl -i -X POST "http://172.19.180.90:8000/api/categories/system" \
    -H "<AUTH_HEADER_USER_NONE>" -H "Content-Type: application/json" \
    -d '{"name":"x","description":"x","icon":"x"}'
  curl -i "http://172.19.180.90:8000/rbac/permissions" -H "<AUTH_HEADER_USER_NONE>"
  ```
- **PASS**: 403 em todas.
- **FAIL**: Operação executada sem permissão / `/rbac/*` acessível sem `rbac:admin`.
- **Severidade**: CRITICAL

### F4-03 · GET com efeitos de escrita *(achado histórico; validar correção)*
- **Objetivo**: Confirmar que pedidos GET nunca alteram o estado de um recurso.
- **Referência**: `/vip/{client}/{hostname}` e `/status/{client}/{hostname}` foram identificados com efeitos de escrita em [src/api/agent_control.py](../src/api/agent_control.py).
- **Passos**: registar o estado inicial; enviar GET para os caminhos antigos com parâmetros de alteração; consultar novamente o recurso; confirmar que o estado não mudou. Depois, validar que a alteração só é aceite pelo método PATCH e pelo corpo definidos no contrato atualizado.
- **Payload de regressão (GET não deve escrever)**:
  ```
  curl -i "<API>/vip/<CLIENT>/<HOSTNAME>?status=true" -H "<AUTH_HEADER>"
  curl -i "<API>/status/<CLIENT>/<HOSTNAME>?status=false" -H "<AUTH_HEADER>"
  ```
- **PASS**: GET devolve 404/405 ou uma resposta de leitura sem alterar dados; alterações são efetuadas apenas por PATCH.
- **FAIL**: qualquer GET altera `vip`, `status` ou outro estado persistente.
- **Severidade**: HIGH

### F4-04 · Brute force / ausência de lockout *(condicional ao mecanismo de autenticação)*
- **Objetivo**: Medir a proteção contra tentativas repetidas de autenticação.
- **Pré-condição**: confirmar a matriz de autenticação. Executar o cenário Basic apenas nos endpoints que realmente aceitam Basic; para Bearer, testar os controlos aplicáveis no fluxo de emissão/autenticação.
- **Passos**: em ambiente isolado, executar uma sequência curta e controlada de tentativas inválidas, aumentando gradualmente apenas dentro dos limites aprovados.
- **Credenciais**: usar variáveis/segredo de teste; não colocar utilizadores ou passwords reais no comando nem no documento.
- **PASS**: limitação, atraso ou bloqueio proporcional após o limiar definido, com registo de auditoria.
- **FAIL**: tentativas ilimitadas sem limitação ou monitorização.
- **Severidade**: HIGH

### F4-05 · Rate Limiting / DoS transversal *(pré-confirmado; execução controlada)*
- **Objetivo**: Validar limites de pedidos e resistência a utilização excessiva sem provocar indisponibilidade não planeada.
- **Pré-condições obrigatórias**: ambiente de teste isolado e base de dados de teste separada; limites de recursos e timeouts configurados; autorização e janela de execução aprovadas. Não executar o teste de carga contra produção ou bases de dados partilhadas sem aprovação específica.
- **Passos**: começar com 1 utilizador/pedido concorrente e aumentar gradualmente para 2, 4, 8 e 12; variar parâmetros para evitar medir apenas cache.
- **Condições de interrupção**: abortar se a BD reiniciar, se as ligações ultrapassarem o limiar definido, se a taxa de erros exceder 20% ou se os recursos ultrapassarem os limites aprovados. Aplicar `statement_timeout`, `work_mem`, `temp_file_limit` e `idle_in_transaction_session_timeout` na BD de teste.
- **PASS**: limites são aplicados (por exemplo, HTTP 429) e o serviço mantém-se dentro dos limites definidos.
- **FAIL**: ausência de limitação ou degradação que ultrapasse os limites de segurança.
- **Severidade**: CRITICAL

### F4-06 · Username Enumeration *(aplicável apenas a fluxos de autenticação por credenciais)*
- **Objetivo**: Distinguir utilizadores válidos de inválidos pela resposta de auth.
- **Passos**: Comparar status/tempo/corpo para user existente (pass errada) vs. inexistente.
- **PASS**: Resposta indistinguível.
- **FAIL**: Diferença mensurável (mensagem/tempo).
- **Severidade**: LOW

### F4-07 · Race Conditions
- **Objetivo**: Estado inconsistente em operações concorrentes.
- **Alvos**: `PATCH /api/assets/bulk/{client_name}`, atribuição de categorias/roles.
- **Passos**: Disparar pedidos concorrentes (Burp Turbo Intruder / `xargs -P`) sobre o mesmo recurso.
- **PASS**: Resultado consistente (transações/locks).
- **FAIL**: Duplicação/estado corrompido.
- **Severidade**: MEDIUM

---

## 5. Matriz de cobertura

| Fase Ars0n | Casos | Alvos principais | Severidade máx. | Estado |
|------------|-------|------------------|-----------------|--------|
| 1 — Infra/DevOps | F1-01…06 | Host header, smuggling, `/openapi.json`, TLS — [amanager_api.service](../deb/systemd/amanager_api.service) | HIGH | ☐ |
| 2 — Core App | F2-01…08 | CORS [app.py](../src/api/app.py), JWT [middleware.py](../src/api/middleware.py), nmap [nmap.py](../src/nmap.py) | CRITICAL | ☐ |
| 3 — Database | F3-01…04 | Query/path params, [asset_manager.py](../src/api/asset_manager.py), erros [agent_control.py](../src/api/agent_control.py) | CRITICAL | ☐ |
| 4 — Creative | F4-01…07 | IDOR/RBAC [db_ac.py](../src/db_ac.py)/[rbac_api.py](../src/api/rbac_api.py), regressão GET read-only e escrita por PATCH [agent_control.py](../src/api/agent_control.py) | CRITICAL | ☐ |

### Achados pré-confirmados por análise estática (validar dinamicamente)

| # | Achado | Severidade | Referência | Caso |
|---|--------|-----------|------------|------|
| 1 | CORS wildcard (`*` origins/methods/headers) | HIGH | [src/api/app.py](../src/api/app.py) | F2-01 |
| 2 | Sem rate limiting em nenhuma camada | CRITICAL | (ausência global) | F4-04, F4-05 |
| 3 | Mutações via GET (`/vip`, `/status`) — achado histórico; correção exige GET read-only e PATCH para escrita | HIGH | [src/api/agent_control.py](../src/api/agent_control.py) | F4-03 |
| 4 | JWT `verify_aud=False`, `verify_ssl=False` | HIGH | [src/api/middleware.py](../src/api/middleware.py) | F2-03, F2-04 |
| 5 | Fuga de erro (`detail=str(e)`, `traceback.print_exc()`) | MEDIUM | [src/api/agent_control.py](../src/api/agent_control.py), [src/api/middleware.py](../src/api/middleware.py) | F3-04 |
| 6 | Segredos hardcoded (DB, Zabbix, Elastic, RT, SSH) | CRITICAL | `conf/config.json`, `deploy.py` | — (gestão de segredos) |
| 7 | Serviço HTTP puro, bind `0.0.0.0:8000` | HIGH | [deb/systemd/amanager_api.service](../deb/systemd/amanager_api.service) | F1-06 |
| 8 | Ownership só por par `client+hostname`/`asset_id+client` | CRITICAL (se IDOR) | [src/db_ac.py:986,1001](../src/db_ac.py) | F4-01 |

> Nota sobre o achado #6: os segredos em `conf/config.json` e `deploy.py` devem ser rodados e movidos para um gestor de segredos / variáveis de ambiente, e removidos do controlo de versões. Não faz parte do teste ativo da API mas é o achado de maior impacto.

> **Estado das decisões transversais:** o método GET é exclusivamente de leitura; as alterações usam PATCH. A política de ownership é 403 para falta de permissão e 404 quando se pretende ocultar a existência do recurso. A estratégia de paginação, cache, SQL, migrações e desempenho está detalhada em `TEST_PLAN.md` e `recomendacoes_api_eficiente.md`.

---

## Template de registo de resultados

```
[ID]      F4-01
[Data]    2026-06-23
[Tester]
[Status]  PASS | FAIL | N/A
[Evidência] (request/response, screenshot, tempo)
[Severidade real]
[Notas / remediação]
```

---

## 6. Resultados da Execução — 2026-06-23

> **Registo histórico:** os resultados abaixo documentam o estado observado em 2026-06-23. Não representam automaticamente o estado atual nem substituem os testes de regressão definidos nas secções anteriores. Após as correções, executar novamente os casos afetados e acrescentar os novos resultados sem apagar este histórico.
> Executado contra `http://172.19.180.90:8000` · conta `eborges` (superadmin)

| ID | Resultado | Evidência | Severidade confirmada |
|----|-----------|-----------|----------------------|
| **F1-01** | PASS | `Host: evil.test` não refletido; `/openapi.json` devolve 401 | INFO |
| **F1-02** | PASS | `Connection: close, Authorization` — auth continuou a ser avaliada (200) | N/A |
| **F1-03** | PASS | `X-Forwarded-For: 127.0.0.1` não alterou controlo de acesso | INFO |
| **F1-04** | N/T | Não testado (requer Burp HTTP Smuggler) | — |
| **F1-05** | **PASS** ⚠️ | `/openapi.json`, `/docs`, `/redoc` **retornam 401** — auth exigida (melhor que o esperado pelo code review; os exempt paths do rbac.py podem ter sido sobrepostos pelo middleware de auth) | INFO |
| **F1-06** | **FAIL** | HTTPS retorna `Status: 000` — serviço só HTTP; credenciais trafegam em claro | HIGH |
| **F2-01** | **FAIL** | `access-control-allow-origin: *` em todos os pedidos (GET + OPTIONS preflight `DELETE`); qualquer origem aceite | HIGH |
| **F2-02** | **FAIL** | Nenhum security header presente (`X-Content-Type-Options`, `X-Frame-Options`, `HSTS`, `CSP` ausentes) | LOW |
| **F2-03** | PASS | Token com assinatura RS256 inválida (sig truncada) → 401; token construído com `alg:none` → 401; token com `aud` errado e assinatura inválida → 401. `verify_aud=False` é mitigado porque a assinatura JWKS é sempre verificada | MEDIUM (risco residual: `verify_aud=False` permite tokens de outros serviços Keycloak com RS256 válido) |
| **F2-04** | PASS | `alg:none` rejeitado (401); assinatura adulterada rejeitada (401) | N/A |
| **F2-06** | PASS | `table_name` em nmap.py é hardcoded; sem caminho a partir de input HTTP | N/A |
| **F2-07** | INFO | `GET /search/169.254.169.254/vsw` devolve 200 (asset não encontrado, sem fetch externo confirmado) | LOW |
| **F2-08** | PASS | Path traversal `..%2F..%2Fetc%2Fpasswd` → 404; sem fuga de ficheiros | N/A |
| **F3-01** | PASS | `search=' OR '1'='1` e `';SELECT pg_sleep(3)--`: tempo de resposta 0.5s (sem delay); `start_date` malformado → sem erro SQL | N/A |
| **F3-02** | PASS | ES injection no `index_pattern_field` → `{"detail":"Not found"}` | N/A |
| **F3-03** | PASS | `/api/clients/vsw/categories/stats` responde em 0.6s (dados vazios no ambiente de teste) | INFO (rever em produção com dados reais) |
| **F3-04** | PASS | Erros de validação Pydantic estruturados, sem stack trace no response body; `Method Not Allowed` genérico | LOW (tracebacks ainda vão para logs — rever `traceback.print_exc()`) |
| **F4-01** | **FAIL** ⚠️ | `/storage/{client_id}` e `/events/{client_id}` retornam 200 para IDs 1, 2, 3 sem validação de pertença ao client autenticado; `/logs/{asset_id}` idem. Qualquer utilizador autenticado pode aceder dados de qualquer cliente se souber o `client_id` numérico | **CRITICAL** |
| **F4-02** | PASS (parcial) | `/rbac/permissions` acessível pelo superadmin. Não testado com conta sem permissões (falta conta `userNone`) | — (rever com conta restrita) |
| **F4-03** | **FAIL** | `GET /vip/vsw/testhost?status=true` → **204 No Content** (escrita confirmada via GET); endpoint de mutação via GET operacional | HIGH |
| **F4-04** | **FAIL** | 20 tentativas Basic-auth com password errada sem qualquer throttle; último código 401 (sem 429) | HIGH |
| **F4-05** | **FAIL** | 50 pedidos concorrentes → todos 200 sem 429; sem rate limiting confirmado | **CRITICAL** |
| **F4-06** | PASS | Utilizador válido + pass errada = 401; utilizador inexistente = 401 — respostas idênticas | N/A |
| **F4-07** | PASS (parcial) | 10 `PATCH /api/assets/bulk/vsw` concorrentes → todos 422 (payload inválido no teste); não confirmado com payload válido | INFO |

---

### Achados confirmados por execução (ordenados por severidade)

| # | Achado | Severidade | Remediação |
|---|--------|-----------|------------|
| 1 | **IDOR em `/storage`, `/events`, `/logs`** — sem validação de pertença ao cliente autenticado nos IDs numéricos | CRITICAL | Adicionar verificação `client_id_belongs_to_user()` em `db_ac.py` antes de devolver dados; nunca confiar em IDs numéricos sem scoping por tenant |
| 2 | **Sem rate limiting** em nenhuma camada (brute force + DoS) | CRITICAL | Adicionar `slowapi` com limites por IP/user em endpoints de auth e pesados; ou configurar nginx rate limit upstream |
| 3 | **CORS wildcard** — `allow_origins=["*"]` permite pedidos autenticados de qualquer origem | HIGH | Restringir `allow_origins` à lista de frontends conhecidos em `src/api/app.py` |
| 4 | **GET-mutation (histórico)** — `/vip/{client}/{hostname}` e `/status/{client}/{hostname}` foram observados a alterar estado via HTTP GET | HIGH | Converter a escrita para `PATCH`; GET deve ser read-only ou responder 404/405 sem alterar dados; executar F4-03 como reteste |
| 5 | **Sem TLS** — serviço exposto em HTTP puro; tokens Bearer e credenciais Basic em claro na rede | HIGH | Adicionar reverse proxy (nginx) com TLS; restringir bind a `127.0.0.1` |
| 6 | **Sem security headers** | LOW | Adicionar middleware FastAPI com `X-Content-Type-Options`, `X-Frame-Options`, `Strict-Transport-Security`, `CSP` |
| 7 | **Segredos hardcoded** em `conf/config.json` e `deploy.py` (DB, Zabbix, Elastic, RT, SSH — fora de âmbito ativo) | CRITICAL | Migrar para variáveis de ambiente ou gestor de segredos; remover do repositório git |


## 7. Alinhamento com os restantes documentos

- [Plano de Testes da API](TEST_PLAN-revisado.md): contém os testes funcionais, os testes de ownership por endpoint, a validação de GET read-only/PATCH, a paginação exclusivamente por cursor, `include_count`, desempenho com 1 milhão de registos, cache, SQL, migrações e testes de carga controlados.
- [Recomendações para construir uma API eficaz e eficiente](recomendacoes_api_eficiente-revisado.md): contém as recomendações técnicas classificadas como obrigatórias, recomendadas ou opcionais.
- Os planos permanecem separados: este documento trata de segurança; o `TEST_PLAN-revisado.md` trata de comportamento funcional e regressão.

### Decisões ainda por confirmar

| Tema | Estado | Ação necessária |
|---|---|---|
| Nome da unit systemd | PENDENTE | Confirmar o nome instalado no servidor e atualizar a referência correspondente no `TEST_PLAN-revisado.md`. |
| Autenticação por endpoint | PENDENTE | Inventariar os endpoints e confirmar se usam Basic, Bearer/Keycloak ou ambos. Executar testes condicionais apenas para os mecanismos efetivamente ativos. |
| OpenAPI por ambiente | Definido | Desenvolvimento/staging com acesso controlado; produção restrita ou desativada. Validar cada ambiente. |
