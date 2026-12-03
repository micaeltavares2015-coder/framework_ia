# Plano de Testes — Asset Manager API

Testes ordenados por dependência. Cada fase assume que as anteriores passaram.

> **Documentos relacionados:** [Plano de Testes de Segurança](security-test-plan-revisado.md) contém os testes de segurança especializados; [Recomendações para construir uma API eficaz e eficiente](recomendacoes_api_eficiente-revisado.md) define os critérios técnicos de paginação, SQL, cache, desempenho e operação. Os documentos permanecem separados e complementares.

**Convenções:**
- `<API>` = `http://172.19.180.90:8000`
- `<CLIENT>` = cliente de teste (ex.: `vsw`)
- `<OUTRO>` = um segundo cliente, diferente de `<CLIENT>` (para ownership checks)
- `<HOSTNAME>` = hostname de um asset real do cliente
- `<ASSET_ID>` = UUID do asset (campo `id` no response de `/hosts/{client}`)
- `<NMAP_HOST>` = host que existe **apenas** no nmap (campo `id: null`, `sources: ["nmap"]`)
- `<AUTH>` = cabeçalho de autenticação a definir por endpoint; a matriz Basic/Bearer permanece **por confirmar**. Não guardar credenciais neste documento.
- ✅ = critério de passagem | ❌ = condição de falha
- 🔒 = teste de ownership (HTTP 403 por falta de permissão ou HTTP 404 quando a política oculta a existência do recurso; a resposta não deve devolver dados nem alterar o estado)
- ⚡ = cenário avançado (concorrência / idempotência / consistência cross-source)

**Modelo de severidade dos resultados:**
- **P0 (bloqueante)** — falha impede operação do sistema; release bloqueado.
- **P1 (grave)** — falha funcional num fluxo principal; corrigir antes de produção.
- **P2 (menor)** — degradação ou edge case; pode ir para backlog.

---

## Setup — Cliente e dados de teste

Antes de correr, garantir um ambiente reproduzível.

**Autenticação — pendente de confirmação:** preencher uma matriz endpoint → mecanismo (Basic, Bearer/Keycloak ou ambos) antes da execução. Os exemplos usam `<AUTH>` como placeholder; quando forem usados comandos shell, definir localmente `AUTH_HEADER` com o cabeçalho correto, sem o guardar no documento, no repositório ou nos logs.

| Endpoint | Método | Mecanismo de autenticação | Perfil / permissões | Evidência / estado |
|---|---|---|---|---|
| `[PATH_1]` | `[GET/POST/PATCH/DELETE]` | `[BASIC / BEARER / AMBOS / NENHUM]` | `[ROLE / SCOPE]` | `[A CONFIRMAR]` |
| `[PATH_2]` | `[MÉTODO]` | `[MECANISMO]` | `[ROLE / SCOPE]` | `[A CONFIRMAR]` |

| # | Passo | Acção | ✅ Pass |
|---|-------|-------|--------|
| S.1 | Cliente isolado | Usar `<CLIENT>=test-<YYYYMMDD>` para não tocar produção | cliente sem assets pré-existentes ou com baseline conhecido |
| S.2 | Asset com agente | Identificar `<HOSTNAME>` com `sources` a incluir `agent_db` | `GET /hosts/<CLIENT>` devolve o asset com `id != null` |
| S.3 | Asset nmap-only | Identificar `<NMAP_HOST>` com `sources == ["nmap"]` e `id == null` | confirmado no response |
| S.4 | Guardar baseline | Percorrer `GET /hosts/<CLIENT>?limit=<MAX_PAGE_SIZE>` usando `next_cursor` até à última página; guardar para diff no teardown | snapshot completo gravado, sem OFFSET |
| S.5 | Segundo cliente | Confirmar que `<OUTRO>` existe e que `<HOSTNAME>` **não** lhe pertence | pré-requisito dos testes 🔒 |
| S.6 | Dataset de desempenho | Preparar dataset sintético e representativo com 1 milhão de registos por tabela relevante, numa BD de teste isolada | volume e distribuição documentados; sem dados de produção |
| S.7 | Limites de carga | Configurar timeouts e limites próprios na BD de teste | limites e condições de interrupção registados |

**Teardown (no fim de tudo):** apagar categorias custom criadas, remover info de rede de teste, apagar classificações de teste, restaurar `status`/`vip` dos assets alterados, e validar que o diff contra o snapshot S.4 está vazio (exceto alterações intencionais).

---

## Fase 0 — Saúde do servidor

| # | Teste | Endpoint / Acção | ✅ Pass | Sev |
|---|-------|------------------|--------|-----|
| 0.1 | API up | `GET <API>/hosts/<CLIENT>` | HTTP 200, JSON com campo `assets` | P0 |
| 0.2 | OpenAPI sem autenticação | `GET <API>/openapi.json` sem credenciais | Desenvolvimento/staging: acesso não autorizado bloqueado; produção: documentação restrita ou desativada | P1 |
| 0.3 | OpenAPI com acesso controlado | `GET <API>/openapi.json` com conta autorizada em desenvolvimento/staging | HTTP 200, contém `paths`; em produção aplicar a política restrita aprovada | P1 |
| 0.4 | Tags organizadas | `GET <API>/openapi.json` → `tags[].name` com acesso autorizado | 14 grupos esperados, ordem correta | P2 |
| 0.5 | Autenticação exigida | `GET <API>/hosts/<CLIENT>` sem header | HTTP 401 ou 403 | P0 |
| 0.6 | Serviço systemd ativo | `systemctl is-active <SERVICE_UNIT>` (no servidor; nome da unit por confirmar) | `active`; confirmar o nome real antes da execução | P0 |
| 0.7 | Logs a escrever | `tail -f /var/log/asset_manager_api.log` | linhas a aparecer | P2 |
| 0.8 | CORS | `OPTIONS <API>/hosts/<CLIENT>` com `Origin` | headers `Access-Control-Allow-*` presentes | P2 |

**Grupos esperados em 0.3:** `Assets`, `Assets - VIP & Status`, `Assets - Notifications`, `Assets - Index Patterns`, `Logs, Events & Storage`, `Asset Categorization`, `Categories - System`, `Categories - Client`, `Security Classification`, `Network Infrastructure`, `Vulnerabilities - Analysis`, `Vulnerabilities - Dashboards & KPIs`, `Vulnerabilities - Resolved`, `Statistics`.

---

## Fase 1 — Listagem de Assets

Dependência: 0

| # | Teste | Endpoint | ✅ Pass | Sev |
|---|-------|----------|--------|-----|
| 1.1 | Listar assets do cliente | `GET <API>/assets/<CLIENT>` | HTTP 200, lista de assets | P0 |
| 1.2 | Hosts com paginação por cursor | `GET <API>/hosts/<CLIENT>?limit=5` | HTTP 200, `assets ≤ 5`, `has_more`, `next_cursor`; `total_count` incluído por omissão para compatibilidade | P0 |
| 1.3 | Paginação coerente | Repetir com `cursor=<NEXT_CURSOR>` e `limit=5` | páginas disjuntas, ordenação estável e sem registos duplicados/perdidos | P1 |
| 1.4 | Filtro por categoria | `GET <API>/hosts/<CLIENT>?Category=Backup` | apenas assets com `category_name == "Backup"` | P1 |
| 1.5 | Filtro por status | `GET <API>/hosts/<CLIENT>?status=true` | todos com `status == true` | P1 |
| 1.6 | Filtro por VIP | `GET <API>/hosts/<CLIENT>?vip=true` | todos com `vip == true` | P1 |
| 1.7 | Filtro por sources | `GET <API>/hosts/<CLIENT>?sources=agent_db,vuln_db` | apenas assets cujo `sources` é exactamente esse conjunto | P2 |
| 1.8 | Asset por hostname (detalhe) | `GET <API>/search/<HOSTNAME>/<CLIENT>` | HTTP 200, `hostname == <HOSTNAME>`, todos os blocos cross-source presentes | P0 |
| 1.9 | Asset por ID | `GET <API>/assets/<CLIENT>/<ASSET_ID>` | HTTP 200, campos `hostname`, `ip` | P1 |
| 1.10 | Assets por categoria | `GET <API>/api/clients/<CLIENT>/assets-by-category` | HTTP 200, agrupado por categoria | P2 |
| 1.11 | Estatísticas do cliente | `GET <API>/asset-stats/<CLIENT>?start_date=2024-01-01&end_date=2026-12-31` | HTTP 200, contagens | P2 |

**Resposta esperada (1.2) — forma:**
```json
{
  "client_name": "vsw",
  "pagination": { "total_count": 42, "limit": 5, "returned_count": 5, "has_more": true, "next_cursor": "<OPAQUE_CURSOR>" },
  "assets": [ { "id": "...", "hostname": "...", "ip": "...", "sources": ["agent_db","vuln_db"], "...": "..." } ]
}
```

---

## Fase 2 — Estado e VIP

Dependência: 1

**Regra obrigatória:** GET é exclusivamente de leitura. Todas as alterações de estado usam PATCH. O contrato de PATCH para `/status` abaixo é o contrato pretendido e deve ser confirmado contra o código/OpenAPI antes da execução; o plano não assume que a implementação já foi alterada.

| # | Teste | Endpoint | ✅ Pass | Sev |
|---|-------|----------|--------|-----|
| 2.1 | Desactivar asset | `PATCH <API>/status/<CLIENT>/<HOSTNAME>` body `{"status":false}` | HTTP 200, estado atualizado conforme contrato | P1 |
| 2.2 | Confirmar desactivação | `GET <API>/hosts/<CLIENT>?search=<HOSTNAME>` | `status == false` | P1 |
| 2.3 | Activar asset | `PATCH <API>/status/<CLIENT>/<HOSTNAME>` body `{"status":true}` | HTTP 200, estado atualizado conforme contrato | P1 |
| 2.4 | GET status não escreve | `GET <API>/status/<CLIENT>/<HOSTNAME>?status=false` | HTTP 404/405 ou resposta de leitura; estado permanece inalterado | P0 |
| 2.5 | 🔒 Status — cliente errado | `PATCH <API>/status/<OUTRO>/<HOSTNAME>` body `{"status":false}` | HTTP 403 ou 404 conforme política de ocultação; dados inalterados | P0 |
| 2.6 | VIP — marcar (PATCH) | `PATCH <API>/vip/<CLIENT>/<HOSTNAME>` body `{"vip":true}` | HTTP 200, `vip` atualizado | P1 |
| 2.7 | VIP — confirmar | `GET <API>/assets/<CLIENT>/vip` | `<HOSTNAME>` presente na lista | P1 |
| 2.8 | VIP — desmarcar | `PATCH <API>/vip/<CLIENT>/<HOSTNAME>` body `{"vip":false}` | HTTP 200, `vip` atualizado | P1 |
| 2.9 | VIP legacy (GET) não escreve | `GET <API>/vip/<CLIENT>/<HOSTNAME>?status=true` | HTTP 404/405 ou resposta de leitura; `vip` permanece inalterado | P0 |
| 2.10 | 🔒 VIP — cliente errado | `PATCH <API>/vip/<OUTRO>/<HOSTNAME>` body `{"vip":true}` | HTTP 403 ou 404 conforme política de ocultação; dados inalterados | P0 |

---

## Fase 3 — Notification Time

Dependência: 1

| # | Teste | Endpoint | Body | ✅ Pass | Sev |
|---|-------|----------|------|--------|-----|
| 3.1 | Listar assets com notification_time | `GET <API>/assets/notification-time` | — | HTTP 200, lista; `notification_time` como matriz | P2 |
| 3.2 | Adicionar intervalo | `POST <API>/assets/<ASSET_ID>/notification-time/add?client_name=<CLIENT>` | `{"time_range":[9,18]}` | HTTP 200, `notification_time` contém `[9,18]` | P1 |
| 3.3 | Adicionar duplicado | repetir 3.2 | — | HTTP 400 | P2 |
| 3.4 | Ordenação | adicionar `[6,8]` depois de `[9,18]` | — | matriz ordenada por hora de início | P2 |
| 3.5 | Remover intervalo | `DELETE <API>/assets/<ASSET_ID>/notification-time/remove?client_name=<CLIENT>` | `{"time_range":[9,18]}` | HTTP 200, `[9,18]` removido | P1 |
| 3.6 | Remover inexistente | `DELETE` com intervalo válido mas ausente (e.g. `[5,6]` após 3.5) | — | HTTP 404 (usar intervalo 0–23; valores fora desse range retornam 422) | P2 |
| 3.7 | Add sem `client_name` | `POST` sem query param | — | HTTP 422 | P2 |
| 3.8 | 🔒 Add — cliente errado | `?client_name=<OUTRO>` | — | HTTP 403 ou 404 conforme política de ocultação; dados inalterados | P0 |
| 3.9 | 🔒 Remove — cliente errado | `?client_name=<OUTRO>` | — | HTTP 403 ou 404 conforme política de ocultação; dados inalterados | P0 |
| 3.10 | asset_id desconhecido | `POST` com UUID inexistente | `{"time_range":[9,18]}` | HTTP 404 | P2 |

---

## Fase 4 — Categorias de Sistema

Dependência: 0

| # | Teste | Endpoint | Body | ✅ Pass | Sev |
|---|-------|----------|------|--------|-----|
| 4.1 | Listar categorias sistema | `GET <API>/api/categories/system` | — | HTTP 200, lista | P1 |
| 4.2 | Criar categoria | `POST <API>/api/categories/system` | `{"name":"TestCat","description":"teste","icon":"box"}` | HTTP 201, `id` retornado | P1 |
| 4.3 | Criar duplicada | repetir 4.2 | — | HTTP 4xx | P2 |
| 4.4 | Actualizar | `PUT <API>/api/categories/system/<ID>` | `{"name":"TestCat2"}` | HTTP 200, nome actualizado | P1 |
| 4.5 | Soft-delete | `DELETE <API>/api/categories/system/<ID>` | — | HTTP 204 | P1 |
| 4.6 | Confirmar removida | `GET <API>/api/categories/system` | — | `TestCat2` não aparece | P1 |

---

## Fase 5 — Categorias por Cliente

Dependência: 4

| # | Teste | Endpoint | ✅ Pass | Sev |
|---|-------|----------|--------|-----|
| 5.1 | Listar categorias do cliente | `GET <API>/api/clients/<CLIENT>/categories` | HTTP 200 | P1 |
| 5.2 | Categorias disponíveis (sistema + custom) | `GET <API>/api/clients/<CLIENT>/categories/available` | inclui categorias de sistema | P1 |
| 5.3 | Criar categoria custom | `POST <API>/api/clients/<CLIENT>/categories` body: `{"name":"Custom1","description":"x"}` | HTTP 201 | P1 |
| 5.4 | Actualizar custom | `PUT <API>/api/clients/<CLIENT>/categories/<ID>` body: `{"name":"Custom1v2"}` | HTTP 200 | P1 |
| 5.5 | Stats por categoria | `GET <API>/api/clients/<CLIENT>/categories/stats` | contagem de assets por categoria | P2 |
| 5.6 | Remover custom | `DELETE <API>/api/clients/<CLIENT>/categories/<ID>` | HTTP 204 | P1 |
| 5.7 | 🔒 Categoria de outro cliente | `PUT <API>/api/clients/<OUTRO>/categories/<ID>` | HTTP 404 | P0 |

---

## Fase 6 — Atribuição de Categoria a Asset

Dependência: 1, 5

| # | Teste | Endpoint | Body | ✅ Pass | Sev |
|---|-------|----------|------|--------|-----|
| 6.1 | Ler categoria actual | `GET <API>/api/assets/<HOSTNAME>/<CLIENT>/category` | — | HTTP 200 ou 404 | P2 |
| 6.2 | Atribuir categoria | `PATCH <API>/api/assets/<HOSTNAME>/<CLIENT>/category` | `{"category_id":<ID>,"reason":"teste"}` | HTTP 200, `category_id` actualizado | P1 |
| 6.3 | Historial de alterações | `GET <API>/api/assets/<HOSTNAME>/<CLIENT>/category/history` | — | inclui registo do passo 6.2 com `changed_by`/`reason` | P1 |
| 6.4 | 🔒 Ownership check | `PATCH <API>/api/assets/<HOSTNAME>/<OUTRO>/category` | mesmo body | HTTP 403 ou 404 conforme política de ocultação; dados inalterados | P0 |
| 6.5 | Bulk — categoria + status | `PATCH <API>/api/assets/bulk/<CLIENT>` | `{"hostname":["<HOSTNAME>"],"category":<ID>,"status":true}` | `updated ≥ 1`, `status_updated ≥ 1` | P1 |
| 6.6 | Bulk — nenhum campo | `PATCH /api/assets/bulk/<CLIENT>` | `{"hostname":["<HOSTNAME>"]}` | `updated == 0` (ou 422 se schema exigir) | P2 |
| 6.7 | 🔒 Bulk — categoria de outro cliente | `category_id` de cliente diferente | — | HTTP 404 (category not found) | P0 |
| 6.8 | Bulk — resposta completa | `PATCH bulk` com mistura de hosts existentes e desconhecidos | — | response tem `promoted` e `not_found` (ver Fase 15) | P1 |

**Resposta esperada (6.5 / 6.8) — forma:**
```json
{
  "updated": 1,
  "category_updated": 1,
  "status_updated": 1,
  "promoted": ["<NMAP_HOST>"],
  "not_found": ["host-que-nao-existe-em-lado-nenhum"]
}
```
- `promoted` = hosts sem agente que existiam no nmap e foram promovidos (ver Fase 15).
- `not_found` = hosts que não existem em agent_control nem nmap → ignorados.

---

## Fase 7 — Classificação de Segurança

Dependência: 1

| # | Teste | Endpoint | Body | ✅ Pass | Sev |
|---|-------|----------|------|--------|-----|
| 7.1 | Criar classificação | `POST <API>/security-classification/assets/<HOSTNAME>?client_name=<CLIENT>` | `{"confidentiality":"Confidencial","integrity":"Alto","availability":"Até 12H","financial_impact":"Médio","business_relevance":"Crítico","asset_value":4}` | HTTP 201 | P1 |
| 7.2 | Ler classificação | `GET <API>/security-classification/assets/<HOSTNAME>?client_name=<CLIENT>` | — | campos iguais aos gravados | P1 |
| 7.3 | Actualizar parcial | `PUT <API>/security-classification/assets/<HOSTNAME>?client_name=<CLIENT>` | `{"asset_value":5}` | HTTP 200, `asset_value=5`, restantes intactos | P1 |
| 7.4 | Listar todas do cliente | `GET <API>/security-classification/clients/<CLIENT>/all` | — | inclui `<HOSTNAME>` | P2 |
| 7.5 | Estatísticas | `GET <API>/security-classification/stats/<CLIENT>` | — | HTTP 200, contagens por nível | P2 |
| 7.6 | 🔒 Ownership — criar | `POST` com `client_name=<OUTRO>` e hostname do cliente | — | HTTP 403 ou 404 conforme política de ocultação; dados inalterados | P0 |
| 7.7 | 🔒 Ownership — actualizar | `PUT` com `client_name=<OUTRO>` | — | HTTP 403 ou 404 conforme política de ocultação; dados inalterados | P0 |
| 7.8 | Apagar classificação | `DELETE <API>/security-classification/assets/<HOSTNAME>?client_name=<CLIENT>` | — | HTTP 200 (`removida com sucesso`) | P1 |
| 7.9 | ❌ Valor inválido | `integrity=Invalido` | — | HTTP 422 | P1 |
| 7.10 | ❌ `asset_value=6` | — | — | HTTP 422 | P2 |
| 7.11 | ❌ Valor em inglês | `integrity=High` | — | HTTP 422 (enums são PT) | P1 |

**Valores válidos:**

| Campo | Valores aceites |
|---|---|
| `confidentiality` | `N/A`, `Confidencial`, `Restrito`, `Uso Interno`, `Público` |
| `integrity` | `N/A`, `Crítico`, `Alto`, `Médio`, `Baixo` |
| `availability` | `N/A`, `Até 12H`, `Até 48H`, `Até 1 semana`, `>1semana` |
| `financial_impact` | `N/A`, `Crítico`, `Alto`, `Médio`, `Baixo` |
| `business_relevance` | `N/A`, `Crítico`, `Alto`, `Médio`, `Baixo` |
| `asset_value` | inteiro `0`–`5` |

> ⚠️ O writer de classificação engole erros de DB e devolve `None` em vez de levantar exceção. Um valor de enum inválido enviado pelo endpoint unificado (Fase 14) **não** dá 500 — devolve `errors.security = "write failed (check enum values are valid)"` e a classificação não fica em `updated_sources`. Validar essa forma de resposta, não só o status code.

---

## Fase 8 — Infraestrutura de Rede — Assets

Dependência: 1

| # | Teste | Endpoint | Body | ✅ Pass | Sev |
|---|-------|----------|------|--------|-----|
| 8.1 | Criar info de rede | `POST <API>/network-infrastructure/clients/<CLIENT>/assets/<HOSTNAME>` | `{"location_name":"DC Test","location_type":"DataCenter","network_segment_name":"SEG-A","is_dmz":false,"vlan_name":"VLAN-10"}` | HTTP 201 | P1 |
| 8.2 | Ler info de rede | `GET .../clients/<CLIENT>/assets/<HOSTNAME>` | — | campos iguais ao gravado | P1 |
| 8.3 | ⚡ Reflexo no /hosts | `GET <API>/hosts/<CLIENT>?search=<HOSTNAME>` | — | `location`, `network_segment`, `vlan` preenchidos (não `N/A`) | P0 |
| 8.4 | ⚡ Join case-insensitive | gravar com `<HOSTNAME>` em maiúsculas, ler `/hosts` com cliente em minúsculas | — | continua a aparecer no `/hosts` (regressão do fix `LOWER()`) | P1 |
| 8.5 | Actualização parcial | `PATCH .../clients/<CLIENT>/assets/<HOSTNAME>` | `{"vlan_name":"VLAN-20"}` | HTTP 200, `vlan_name=VLAN-20`, resto intacto | P1 |
| 8.6 | Actualizar só localização | `PUT .../assets/<HOSTNAME>/location` | `{"location_name":"DC Test","location_type":"DataCenter"}` | HTTP 200 | P2 |
| 8.7 | Actualizar só segmento | `PUT .../assets/<HOSTNAME>/network-segment` | `{"network_segment_name":"SEG-B","is_dmz":true}` | HTTP 200 | P2 |
| 8.8 | Actualizar só VLAN | `PUT .../assets/<HOSTNAME>/vlan` | `{"vlan_name":"VLAN-30"}` | HTTP 200 | P2 |
| 8.9 | 🔒 Ownership — POST | `POST` com `<OUTRO>` | — | HTTP 403 ou 404 conforme política de ocultação; dados inalterados | P0 |
| 8.10 | 🔒 Ownership — PATCH | `PATCH` com `<OUTRO>` | — | HTTP 403 ou 404 conforme política de ocultação; dados inalterados | P0 |
| 8.11 | 🔒 Ownership — DELETE | `DELETE` com `<OUTRO>` | — | HTTP 403 ou 404 conforme política de ocultação; dados inalterados | P0 |
| 8.12 | Apagar info de rede | `DELETE .../clients/<CLIENT>/assets/<HOSTNAME>` | — | HTTP 204 | P1 |
| 8.13 | Ler após delete | `GET .../clients/<CLIENT>/assets/<HOSTNAME>` | — | HTTP 404 | P1 |
| 8.14 | PATCH sem campos | `PATCH` body `{}` | — | HTTP 400 | P2 |

---

## Fase 9 — Infraestrutura de Rede — Catálogo

Dependência: 8 (assets de rede criados para testar cascade)

### 9A — Locations

| # | Teste | Endpoint | Body | ✅ Pass | Sev |
|---|-------|----------|------|--------|-----|
| 9.1 | Criar location | `POST <API>/network-infrastructure/clients/<CLIENT>/locations` | `{"location_name":"DC Lisboa","location_type":"DataCenter"}` | HTTP 201 | P1 |
| 9.2 | Criar duplicada | repetir 9.1 | — | HTTP 409 | P2 |
| 9.3 | Listar locations | `GET .../clients/<CLIENT>/locations` | — | inclui `DC Lisboa` | P1 |
| 9.4 | Renomear (cascade) | `PUT .../clients/<CLIENT>/locations/DC%20Lisboa` | `{"location_name":"DC Lisbon"}` | HTTP 200; assets associados actualizados | P1 |
| 9.5 | Assets na location | `GET .../clients/<CLIENT>/locations/DC%20Lisbon/assets` | — | HTTP 200 | P2 |
| 9.6 | Apagar (cascade) | `DELETE .../clients/<CLIENT>/locations/DC%20Lisbon` | — | HTTP 204; assets soft-deleted | P1 |
| 9.7 | Apagar inexistente | `DELETE .../clients/<CLIENT>/locations/naoexiste` | — | HTTP 404 | P2 |

### 9B — Network Segments

| # | Teste | Endpoint | Body | ✅ Pass | Sev |
|---|-------|----------|------|--------|-----|
| 9.8 | Criar segmento | `POST .../clients/<CLIENT>/network-segments` | `{"segment_name":"DMZ-Test","is_dmz":true}` | HTTP 201 | P1 |
| 9.9 | Criar duplicado | repetir 9.8 | — | HTTP 409 | P2 |
| 9.10 | Listar segmentos | `GET .../clients/<CLIENT>/network-segments` | — | inclui `DMZ-Test` | P1 |
| 9.11 | Renomear (cascade) | `PUT .../clients/<CLIENT>/network-segments/DMZ-Test` | `{"segment_name":"DMZ-Prod"}` | HTTP 200 | P1 |
| 9.12 | Assets no segmento | `GET .../clients/<CLIENT>/network-segments/DMZ-Prod/assets` | — | HTTP 200 | P2 |
| 9.13 | Apagar (cascade) | `DELETE .../clients/<CLIENT>/network-segments/DMZ-Prod` | — | HTTP 204 | P1 |
| 9.14 | Apagar inexistente | `DELETE .../clients/<CLIENT>/network-segments/naoexiste` | — | HTTP 404 | P2 |

### 9C — VLANs

| # | Teste | Endpoint | Body | ✅ Pass | Sev |
|---|-------|----------|------|--------|-----|
| 9.15 | Criar VLAN | `POST .../clients/<CLIENT>/vlans` | `{"vlan_name":"VLAN-TEST","vlan_description":"Teste"}` | HTTP 201 | P1 |
| 9.16 | Criar duplicada | repetir 9.15 | — | HTTP 409 | P2 |
| 9.17 | Listar VLANs | `GET .../clients/<CLIENT>/vlans` | — | inclui `VLAN-TEST` | P1 |
| 9.18 | Renomear (cascade) | `PUT .../clients/<CLIENT>/vlans/VLAN-TEST` | `{"vlan_name":"VLAN-PROD"}` | HTTP 200 | P1 |
| 9.19 | Assets na VLAN | `GET .../clients/<CLIENT>/vlans/<VLAN_ID>/assets` | — | HTTP 200 | P2 |
| 9.20 | Apagar (cascade) | `DELETE .../clients/<CLIENT>/vlans/VLAN-PROD` | — | HTTP 204 | P1 |
| 9.21 | Apagar inexistente | `DELETE .../clients/<CLIENT>/vlans/naoexiste` | — | HTTP 404 | P2 |

### 9D — Estatísticas

| # | Teste | Endpoint | ✅ Pass | Sev |
|---|-------|----------|--------|-----|
| 9.22 | Resumo de infraestrutura | `GET .../clients/<CLIENT>/statistics/summary` | HTTP 200, contagens de locations/segments/vlans | P2 |
| 9.23 | Estatísticas por location | `GET .../clients/<CLIENT>/statistics/locations` | HTTP 200, lista com `asset_count` | P2 |

---

## Fase 10 — Dados Históricos

Dependência: 1

| # | Teste | Endpoint | ✅ Pass | Sev |
|---|-------|----------|--------|-----|
| 10.1 | Logs de um asset | `GET <API>/logs/<ASSET_ID>` | HTTP 200, dados | P1 |
| 10.2 | Storage do cliente | `GET <API>/storage/<CLIENT>` | HTTP 200 | P1 |
| 10.3 | Storage filtrado por asset | `GET <API>/storage/<CLIENT>?asset_id=<ASSET_ID>` | só dados desse asset | P2 |
| 10.4 | 🔒 Storage — asset de outro cliente | `?asset_id=<ID_DE_OUTRO>` | HTTP 403 ou 404 conforme política de ocultação; dados inalterados | P0 |
| 10.5 | Events do cliente | `GET <API>/events/<CLIENT>` | HTTP 200 | P1 |
| 10.6 | Events filtrado por asset | `GET <API>/events/<CLIENT>?asset_id=<ASSET_ID>` | só dados desse asset | P2 |
| 10.7 | 🔒 Events — asset de outro cliente | `?asset_id=<ID_DE_OUTRO>` | HTTP 403 ou 404 conforme política de ocultação; dados inalterados | P0 |
| 10.8 | Contagem de assets por período | `GET <API>/get_count_assets/<CLIENT>?start_date=2024-01-01&end_date=2025-01-01` | HTTP 200, contagens | P2 |
| 10.9 | Filtro por data (storage) | `GET <API>/storage/<CLIENT>?start_date=2024-01-01&end_date=2025-12-31` | HTTP 200 | P2 |
| 10.10 | 🔒 Logs — asset de outro cliente | `GET <API>/logs/<ASSET_ID_DE_OUTRO>` autenticado como `<CLIENT>` | HTTP 403 ou 404 conforme política de ocultação; nenhum dado de outro cliente devolvido | P0 |

---

## Fase 11 — Vulnerabilidades (só leitura)

Dependência: 1

| # | Teste | Endpoint | ✅ Pass | Sev |
|---|-------|----------|--------|-----|
| 11.1 | Listar vulnerabilidades | `GET <API>/clients/<CLIENT>/vulnerabilities` | HTTP 200 | P1 |
| 11.2 | Filtro por criticidade | `?criticality=critical` | só `critical` | P1 |
| 11.3 | Excluir Defender | `?exclude_defender=true` | exclui entradas sem criticidade | P2 |
| 11.4 | Vulnerabilidades de um host | `GET <API>/clients/<CLIENT>/hosts/<HOSTNAME>/vulnerabilities` | HTTP 200 | P1 |
| 11.5 | Sumário por criticidade | `GET <API>/clients/<CLIENT>/vulnerabilities/summary` | totais `critical`, `high`, `medium`, `low` | P1 |
| 11.6 | Sumário por categoria | `GET <API>/clients/<CLIENT>/vulnerabilities/summary_category` | HTTP 200 | P2 |
| 11.7 | Dashboard completo | `GET <API>/clients/<CLIENT>/dashboard` | HTTP 200 | P1 |
| 11.8 | KPIs do cliente | `GET <API>/clients/<CLIENT>/kpis` | 14 campos de KPI | P1 |
| 11.9 | KPIs globais | `GET <API>/dashboard/kpis` | HTTP 200 | P2 |
| 11.10 | Vulnerabilidades resolvidas | `GET <API>/clients/<CLIENT>/vulnerabilities/resolved` | HTTP 200 | P2 |
| 11.11 | Timeline de resolução | `GET <API>/clients/<CLIENT>/vulnerabilities/resolved/timeline?days=30` | HTTP 200 | P2 |
| 11.12 | Lista de scans | `GET <API>/clients/<CLIENT>/vulnerability-scans/` | HTTP 200 | P2 |

---

## Fase 12 — Index Pattern Field (admin)

Dependência: 0

| # | Teste | Endpoint | Body | ✅ Pass | Sev |
|---|-------|----------|------|--------|-----|
| 12.1 | Listar todos | `GET <API>/index_pattern_field` | — | HTTP 200 | P2 |
| 12.2 | Criar | `POST <API>/index_pattern_field` | `{"index":"test-idx-*","hostname":"host.name","threshold":100}` | HTTP 200 | P2 |
| 12.3 | Ler específico | `GET <API>/index_pattern_field/test-idx-*` | — | campos iguais ao criado | P2 |
| 12.4 | Actualizar | `PUT <API>/index_pattern_field/test-idx-*` | `{"threshold":200}` | HTTP 200 | P2 |
| 12.5 | Apagar | `DELETE <API>/index_pattern_field/test-idx-*` | — | HTTP 200 | P2 |
| 12.6 | Ler após apagar | `GET <API>/index_pattern_field/test-idx-*` | — | HTTP 404 | P2 |

---

## Fase 13 — Testes Negativos / Robustez

| # | Teste | Cenário | ✅ Pass | Sev |
|---|-------|---------|--------|-----|
| 13.1 | Asset inexistente | `GET <API>/assets/<CLIENT>/uuid-nao-existe` | HTTP 404 ou lista vazia, não 500 | P1 |
| 13.2 | Hostname inexistente em categoria | `GET <API>/api/assets/naoexiste/<CLIENT>/category` | HTTP 404 | P2 |
| 13.3 | Classificação duplicada | `POST security-classification` duas vezes | HTTP 4xx na segunda (conflict ou update) | P2 |
| 13.4 | PATCH sem body | `PATCH .../network-infrastructure/.../assets/<H>` body `{}` | HTTP 400 | P2 |
| 13.5 | Notification-time — asset_id desconhecido | `POST notification-time/add?client_name=<CLIENT>` com UUID falso | HTTP 404 | P2 |
| 13.6 | Category não disponível para cliente | `PATCH category` com `category_id` de outro cliente | HTTP 404 | P1 |
| 13.7 | Bulk sem `hostname` | `PATCH /api/assets/bulk/<CLIENT>` body `{"category":1}` sem hostname | HTTP 422 | P2 |
| 13.8 | Cliente inexistente | `GET <API>/hosts/cliente-nao-existe` | HTTP 200 lista vazia (não 500) | P1 |
| 13.9 | Sem autenticação | `POST .../category` sem `Authorization` | HTTP 401 ou 403 | P0 |
| 13.10 | Intervalo de horas inválido | `notification-time/add` com `[25, 30]` | HTTP 422 | P2 |
| 13.11 | Payload malformado | `PUT` unificado com JSON inválido | HTTP 422, não 500 | P1 |
| 13.12 | Encoding de acentos | criar classificação com `Até 12H` via JSON UTF-8 | gravado correto, sem mojibake | P1 |

---

## Fase 14 — Edição Unificada (multi-source) ⚡

Dependência: 1, 7, 8

Endpoint único `PUT /assets/{client}/{asset_ref}` que distribui os campos pelas 4 fontes (agent_control, vuln_db, security, network) numa só chamada. `asset_ref` pode ser **UUID ou hostname**. `hostname`/`ip` são imutáveis (ignorados se enviados). A resposta lista `updated_sources` e, em caso de falha parcial, `errors` por fonte.

**Mapa campo → fonte:**

| Fonte | Campos |
|---|---|
| `agent_control` | `operating_system`, `operational_status`, `notification`, `vip`, `status` |
| `vuln_db` | `owner`, `internal_external_management`, `confidential_data`, `exposed_to_internet`, `critical_to_business` |
| `security` | `confidentiality`, `integrity`, `availability`, `financial_impact`, `business_relevance`, `asset_value` |
| `network` | `location_name`, `location_type`, `location_address`, `network_segment_name`, `network_segment_description`, `is_dmz`, `vlan_name`, `vlan_description` |

| # | Teste | Endpoint | Body | ✅ Pass | Sev |
|---|-------|----------|------|--------|-----|
| 14.1 | Editar 1 fonte (agente) | `PUT <API>/assets/<CLIENT>/<HOSTNAME>` | `{"operating_system":"Ubuntu 24.04"}` | HTTP 200, `updated_sources == ["agent_control"]` | P0 |
| 14.2 | Editar por UUID | `PUT <API>/assets/<CLIENT>/<ASSET_ID>` | `{"vip":true}` | HTTP 200, `asset_id == <ASSET_ID>` | P1 |
| 14.3 | Editar várias fontes numa chamada | `PUT <API>/assets/<CLIENT>/<HOSTNAME>` | `{"operating_system":"RHEL 9","owner":"SecOps","integrity":"Alto","location_name":"DC-LX"}` | HTTP 200, `updated_sources` contém `agent_control`, `vuln_db`, `security`, `network` | P0 |
| 14.4 | ⚡ Consistência cross-source | após 14.3, `GET <API>/search/<HOSTNAME>/<CLIENT>` | — | todos os 4 campos reflectidos | P0 |
| 14.5 | ⚡ Reflexo no /hosts | após 14.3, `GET <API>/hosts/<CLIENT>?search=<HOSTNAME>` | — | `operating_system`, `owner`, `location` actualizados | P1 |
| 14.6 | Campos imutáveis ignorados | `PUT <API>/assets/<CLIENT>/<HOSTNAME>` | `{"hostname":"OUTRO","ip":"1.2.3.4","vip":true}` | HTTP 200; `hostname`/`ip` inalterados; só `vip` muda | P1 |
| 14.7 | Falha parcial (enum inválido) | `PUT <API>/assets/<CLIENT>/<HOSTNAME>` | `{"owner":"NetOps","integrity":"High"}` | HTTP 200; `updated_sources` tem `vuln_db`; `errors.security` presente | P1 |
| 14.8 | Nenhum campo editável | `PUT <API>/assets/<CLIENT>/<HOSTNAME>` | `{}` | HTTP 400, `detail` = "No editable fields provided" | P2 |
| 14.9 | 🔒 Cliente errado | `PUT <API>/assets/<OUTRO>/<HOSTNAME>` | `{"vip":true}` | HTTP 403 ou 404 conforme política de ocultação; dados inalterados | P0 |
| 14.10 | asset_ref inexistente | `PUT <API>/assets/<CLIENT>/host-fantasma` | `{"vip":true}` | HTTP 404 ("Asset not found in agent_control or nmap") | P1 |
| 14.11 | ❌ `operational_status` inválido | `PUT` com `{"operational_status":"Blue"}` | — | `errors.agent_control` presente (CHECK só aceita Green/Yellow/Red) | P1 |

**Resposta esperada (14.3) — forma:**
```json
{
  "status": 200,
  "detail": "Asset updated",
  "asset_id": "26050409-3766-43a6-bfc4-542be063f350",
  "updated_sources": ["agent_control", "vuln_db", "security", "network"]
}
```

**Resposta esperada (14.7) — falha parcial:**
```json
{
  "status": 200,
  "detail": "Asset updated",
  "asset_id": "...",
  "updated_sources": ["vuln_db"],
  "errors": { "security": "write failed (check enum values are valid)" }
}
```

---

## Fase 15 — Promoção de assets nmap-only ⚡

Dependência: 1, 14

Hosts que só existem no nmap (`id: null`, `sources: ["nmap"]`) não têm registo em agent_control e por isso não podem ter status/edições. Na **primeira** edição (PUT unificado) ou toggle de status (bulk), são auto-promovidos: cria-se uma linha mínima em `agent_control.asset` (categoria `nmap-discovered`, `operational_status="Yellow"`, `notification=false`).

| # | Teste | Endpoint | Body | ✅ Pass | Sev |
|---|-------|----------|------|--------|-----|
| 15.1 | Pré-condição | `GET <API>/hosts/<CLIENT>?search=<NMAP_HOST>` | — | `id == null`, `sources == ["nmap"]` | P1 |
| 15.2 | Promoção por edição | `PUT <API>/assets/<CLIENT>/<NMAP_HOST>` | `{"vip":true}` | HTTP 200, `asset_id` é um UUID novo | P0 |
| 15.3 | ⚡ Confirmar promoção | `GET <API>/hosts/<CLIENT>?search=<NMAP_HOST>` | — | `id != null`, `sources` inclui `agent_db` | P0 |
| 15.4 | ⚡ Idempotência | repetir 15.2 com `{"vip":false}` | — | HTTP 200, **mesmo** `asset_id` (não cria duplicado) | P0 |
| 15.5 | Promoção via bulk status | `PATCH <API>/api/assets/bulk/<CLIENT>` | `{"hostname":["<NMAP_HOST2>"],"status":true}` | `promoted` contém `<NMAP_HOST2>`, `status_updated ≥ 1` | P1 |
| 15.6 | Host verdadeiramente inexistente | `PATCH bulk` com `{"hostname":["nao-existe-em-nada"],"status":true}` | — | `not_found` contém o host; `promoted` vazio | P1 |
| 15.7 | hostname/ip preservados | após 15.2, comparar `hostname`/`ip` com 15.1 | — | iguais (a promoção não altera as chaves de junção) | P1 |
| 15.8 | Categoria da promoção | `GET <API>/api/assets/<NMAP_HOST>/<CLIENT>/category` | — | categoria `nmap-discovered` (ou Generic, conforme regra) | P2 |

> Nota: como `operational_status` da promoção é `Yellow` por causa do CHECK constraint, validar que não vem `N/A` nem outro valor.

---

## Fase 16 — Pesquisa e Filtros combinados ⚡

Dependência: 1

`?search=` faz match por substring (case-insensitive) em **hostname OU ip**, aplicado **antes da paginação por cursor**. Por omissão, `include_count=true` e `total_count` reflecte o conjunto filtrado; com `include_count=false`, a API omite `total_count` e devolve `has_more`/`next_cursor` sem executar COUNT. Funciona em todas as fontes (incl. nmap-only).

| # | Teste | Endpoint | ✅ Pass | Sev |
|---|-------|----------|--------|-----|
| 16.1 | Match parcial por hostname | `GET <API>/hosts/<CLIENT>?search=VSW-EX` | devolve `VSW-EXAMPLE01`, `VSW-EXAMPLE02`, … | P0 |
| 16.2 | Case-insensitive | `?search=vsw-ex` (minúsculas) | mesmo resultado que 16.1 | P1 |
| 16.3 | Match parcial por IP | `?search=10.20.99` | devolve assets cujo IP contém `10.20.99` | P1 |
| 16.4 | Sem match | `?search=zzzznomatch` (COUNT por omissão) | `pagination.total_count == 0`, `assets == []` | P1 |
| 16.5 | ⚡ total_count pré-paginação | `?search=VSW&limit=2&include_count=true` | `returned_count ≤ 2`, mas `total_count` = nº real de matches | P0 |
| 16.11 | Cursor inválido | `?limit=2&cursor=valor-inválido` | HTTP 400; nenhum resultado parcial ambíguo | P1 |
| 16.12 | OFFSET/skip não suportado | `?limit=2&offset=10` ou `?skip=10` | HTTP 422; paginação exclusivamente por cursor | P1 |
| 16.13 | COUNT desativado | `?search=VSW&limit=2&include_count=false` | Sem `total_count`; `has_more` e `next_cursor` corretos; não executa COUNT | P1 |
| 16.14 | Cursor e ordenação estável | Percorrer todas as páginas com `next_cursor` | Sem duplicados/perdas; ordenação termina numa chave única | P0 |
| 16.6 | Search vazio = sem filtro | `?search=` (ou só espaços) | igual a sem `search` | P2 |
| 16.7 | Search + status | `?search=VSW&status=true` | match de texto **E** `status==true` | P1 |
| 16.8 | Search + sources | `?search=VSW&sources=agent_db,vuln_db` | match de texto **E** sources exactos | P2 |
| 16.9 | Search + Category | `?search=VSW&Category=Firewalls` | ambos os filtros aplicados | P2 |
| 16.10 | Match a nmap-only | `?search=<NMAP_HOST>` | aparece mesmo com `id == null` | P1 |

---

## Fase 17 — Concorrência, Idempotência & Integridade ⚡

Dependência: 14, 15

Cenários que validam comportamento sob repetição e acesso paralelo.

| # | Teste | Cenário | ✅ Pass | Sev |
|---|-------|---------|--------|-----|
| 17.1 | PUT repetido (idempotente) | mesmo `PUT` unificado 3× com o mesmo body | mesmo resultado, sem erro, sem duplicação | P1 |
| 17.2 | Promoção concorrente | 5× `PUT` em paralelo sobre o **mesmo** `<NMAP_HOST>` | exactamente 1 linha criada em agent_control (mesmo `asset_id` em todas as respostas) | P0 |
| 17.3 | Bulk com hostnames duplicados | `PATCH bulk` body `{"hostname":["<H>","<H>"],"status":false}` | sem erro; `status_updated` coerente; sem dupla auditoria inconsistente | P2 |
| 17.4 | Edições paralelas a fontes distintas | em paralelo: `PUT {"owner":"A"}` e `PUT {"vip":true}` | ambas aplicadas, sem perda de update (fontes diferentes) | P1 |
| 17.5 | Network info — race de upsert | 2× `POST` network-infra simultâneos | `ON CONFLICT` resolve; 1 só linha; sem 500 | P2 |
| 17.6 | Consistência após delete+recreate | criar info de rede → apagar → recriar → `GET /hosts` | reflecte o estado final, sem registo soft-deleted "fantasma" | P1 |
| 17.7 | Pool de conexões sob carga | 50 pedidos concorrentes a `GET /hosts/<CLIENT>` | todos 200 (pool aguenta; threadpool=100) | P1 |

**Exemplo (17.2) — promoção concorrente:**
```bash
for i in $(seq 1 5); do
  curl -s -H "$AUTH_HEADER" -X PUT \
    "<API>/assets/<CLIENT>/<NMAP_HOST>" \
    -H "Content-Type: application/json" -d '{"vip":true}' &
done; wait
# ✅ todas as respostas devem ter o MESMO asset_id
```

---

## Fase 18 — Contratos de Resposta & OpenAPI

Dependência: 0

| # | Teste | Acção | ✅ Pass | Sev |
|---|-------|-------|--------|-----|
| 18.1 | Schema de paginação | validar `/hosts` contra schema (`limit`, `returned_count`, `has_more`, `next_cursor`; `total_count` opcional conforme `include_count`) | conforme | P2 |
| 18.2 | Todas as rotas têm `summary` | varrer `openapi.json` → cada path-operation tem `summary` | 100% com summary | P2 |
| 18.3 | Todas as rotas têm `tags` | varrer `openapi.json` | nenhuma rota sem tag | P2 |
| 18.4 | Tags só do conjunto esperado | comparar tags usadas vs os 14 grupos | sem tags órfãs/antigas | P2 |
| 18.5 | Forma de erro consistente | 404/422/400 devolvem `{"detail": ...}` | sempre `detail` | P1 |
| 18.6 | Resposta de ownership | qualquer teste 🔒 | HTTP 403 por falta de permissão ou HTTP 404 quando se oculta a existência do recurso; nenhum dado é devolvido | P0 |

**Snippet de validação (18.2/18.3):**
```bash
curl -s -H "$AUTH_HEADER" "<API>/openapi.json" | \
  python -c "import sys,json; d=json.load(sys.stdin); \
  miss=[(p,m) for p,ops in d['paths'].items() for m,o in ops.items() \
  if 'summary' not in o or 'tags' not in o]; \
  print('SEM summary/tags:', miss) if miss else print('OK: todas as rotas documentadas')"
```

---

---

## Fase 19 — Desempenho e escalabilidade (1 milhão de registos)

**Dependência:** ambiente de teste isolado, dataset sintético representativo e limites de recursos aprovados.

O cenário de aceitação deve utilizar **1 milhão de registos por tabela relevante**, conforme aplicabilidade e capacidade do ambiente. Os dados devem reproduzir distribuições, relações, valores nulos e cardinalidades semelhantes às reais. Não utilizar dados de produção sem autorização e anonimização.

| # | Teste | Cenário | ✅ Pass | Sev |
|---|-------|---------|--------|-----|
| 19.1 | Dataset de referência | Preparar 1 milhão de registos por tabela relevante | Volume, distribuição e relações documentados; carga concluída sem inconsistências | P0 |
| 19.2 | Primeira página | Listagem com limite máximo habitual e cache fria | Latências dentro dos SLO definidos; payload limitado | P1 |
| 19.3 | Página profunda por cursor | Percorrer páginas até uma posição profunda usando `next_cursor` | Custo não cresce proporcionalmente à profundidade como OFFSET; sem duplicados/perdas | P0 |
| 19.4 | Ordenação estável | Cursor com ordenação por data e chave única | Ordem determinística, incluindo tratamento de NULLS LAST | P1 |
| 19.5 | COUNT por omissão | Listagem sem `include_count` | `total_count` incluído para compatibilidade; valor corresponde ao conjunto filtrado | P1 |
| 19.6 | COUNT opcional | Listagem com `include_count=false` | Não executa COUNT; omite `total_count` e devolve `has_more`/`next_cursor` | P0 |
| 19.7 | Pesquisa e filtros | Pesquisa por hostname/IP e combinação de filtros | Resultados corretos e latência dentro dos limites | P1 |
| 19.8 | Limite máximo de página | Enviar `limit` acima do máximo do endpoint | HTTP 422 e nenhum processamento excessivo | P1 |
| 19.9 | Tamanho da resposta | Comparar lista resumida com detalhe | Listas não devolvem colunas pesadas desnecessárias; payload dentro do limite | P1 |
| 19.10 | Latência p50/p95/p99 | Executar perfil de carga aprovado | Valores cumprem os SLO definidos antes do teste | P1 |
| 19.11 | CPU e memória | Medir API e PostgreSQL durante a execução | Sem crescimento anormal nem saturação fora dos limites | P1 |
| 19.12 | Pool de ligações | Medir workers × pools por worker | Ligações totais ficam dentro de `max_connections` com margem operacional | P0 |
| 19.13 | Rede e serialização | Comparar tempo no servidor com tempo observado pelo cliente | Separação entre query, serialização, fila e transferência documentada | P2 |

**Métricas a registar:** latência p50/p95/p99, throughput, taxa de erros, bytes por resposta, CPU, memória, ligações à BD, tempo SQL, tempo de serialização e cache hit/miss.

---

## Fase 20 — Regressão de SQL, índices, agregações e cache

**Dependência:** Fase 19 e endpoints que utilizam as otimizações.

| # | Teste | Cenário | ✅ Pass | Sev |
|---|-------|---------|--------|-----|
| 20.1 | Equivalência antigo/novo | Executar consulta de referência e consulta otimizada com os mesmos dados | Resultados iguais, incluindo casos NULL e limites | P0 |
| 20.2 | EXPLAIN ANALYZE | Inspecionar consultas principais com dataset de 1 milhão | Plano, estimativas, scans, sorts e joins analisados; qualquer Seq Scan relevante é justificado, não proibido automaticamente | P1 |
| 20.3 | Paginação em duas fases | Selecionar primeiro IDs da página e depois detalhes | Mesmos recursos e ordem; colunas grandes não são carregadas sem necessidade | P1 |
| 20.4 | NOT EXISTS e NULL | Comparar filtro com casos contendo NULL | Sem alteração semântica inesperada | P1 |
| 20.5 | Filtros por relação | Filtrar por categoria/entidade com EXISTS ou join adequado | Não envia listas massivas de identificadores do cliente para a BD | P1 |
| 20.6 | Agregação SQL | Comparar agregação no SQL com cálculo de referência | Totais e agrupamentos equivalentes | P1 |
| 20.7 | COUNT DISTINCT | Comparar com COUNT(*) quando a relação é comprovadamente 1-para-1 | Resultado equivalente; DISTINCT só é removido quando não há duplicados reais | P2 |
| 20.8 | Índices parciais/de cobertura | Validar índices previstos e plano de execução | Índices existem, são adequados ao predicado e não degradam escrita de forma inaceitável | P1 |
| 20.9 | Cache fria e quente | Medir primeiro pedido e pedidos seguintes | Tempos e resultados registados separadamente | P1 |
| 20.10 | Invalidação da cache | Alterar/importar dados e repetir consulta | Cache deixa de servir valor obsoleto dentro do SLA definido | P0 |
| 20.11 | Chave canónica da cache | Invocar função com argumentos equivalentes por omissão/nome | Mesma chave para chamadas semanticamente idênticas | P1 |
| 20.12 | Cache partilhada entre workers | Fazer pedido por workers diferentes | Resultado reutilizado de forma coerente, quando cache partilhada é adotada | P2 |
| 20.13 | Stale-while-revalidate | Consultar durante renovação | Um renovador por chave; dados dentro da idade máxima configurada | P2 |
| 20.14 | Pré-aquecimento | Executar rotina de prewarm com pausa | Não provoca concorrência excessiva nem degradação dos utilizadores | P2 |
| 20.15 | Vista materializada | Comparar vista com consulta completa | Valores iguais para os parâmetros cobertos; refresh e índice único validados | P1 |
| 20.16 | Fallback da vista | Simular vista indisponível ou não criada em ambiente de teste | Caminho de consulta completa funciona corretamente | P1 |
| 20.17 | Serialização JSON | Comparar saída otimizada com resposta de referência | JSON equivalente, tipos e valores preservados | P2 |
| 20.18 | Colunas de lista | Comparar listagem e detalhe | Campos grandes são devolvidos apenas quando necessários | P1 |

**Nota:** a escolha de cache, vista materializada, trigger ou pré-agregação depende da semântica e frequência de atualização do endpoint. Não introduzir estes mecanismos sem medir e verificar a equivalência dos resultados.

---

## Fase 21 — Migrações Alembic, índices e vistas

**Dependência:** base de dados de teste isolada e versão de esquema identificada.

| # | Teste | Cenário | ✅ Pass | Sev |
|---|-------|---------|--------|-----|
| 21.1 | Migração a partir de BD vazia | Executar `alembic upgrade head` numa BD descartável | Esquema criado sem erros e versão Alembic correta | P0 |
| 21.2 | Migração a partir da versão anterior | Restaurar esquema da versão anterior e aplicar migrações | Upgrade concluído sem perda de dados não prevista | P0 |
| 21.3 | Idempotência operacional | Reexecutar verificação de versão/migração conforme o processo aprovado | Não reaplica alterações indevidamente nem deixa esquema inconsistente | P1 |
| 21.4 | Índices | Confirmar existência, definição e colunas dos índices criados | Índices correspondem às migrações e às consultas alvo | P1 |
| 21.5 | Utilização dos índices | Validar planos com `EXPLAIN (ANALYZE, BUFFERS)` | Utilização/ausência de utilização é explicada com base em seletividade e estatísticas | P1 |
| 21.6 | Vistas e vistas materializadas | Confirmar criação e definição após migração | Definição e dependências corretas | P1 |
| 21.7 | Equivalência de vistas | Comparar resultados com consulta de referência | Resultados iguais para o âmbito suportado | P0 |
| 21.8 | Refresh concorrente | Se aplicável, testar `REFRESH MATERIALIZED VIEW CONCURRENTLY` | Refresh termina sem bloquear leituras de forma incompatível; índice único necessário existe | P1 |
| 21.9 | Rollback de migração | Testar downgrade apenas em BD descartável quando suportado | Resultado documentado; sem assumir reversibilidade de migrações destrutivas | P2 |
| 21.10 | Compatibilidade da aplicação | Executar testes funcionais após upgrade | Endpoints e dados continuam coerentes | P0 |

---

## Fase 22 — Testes de carga controlados e salvaguardas

**Dependência:** autorização específica, BD de teste separada e limites operacionais definidos.

| # | Teste | Cenário | ✅ Pass | Sev |
|---|-------|---------|--------|-----|
| 22.1 | Isolamento da BD | Confirmar que o teste usa uma BD de teste separada | Nenhuma BD de produção/partilhada é alvo | P0 |
| 22.2 | Limites da BD | Configurar `statement_timeout`, `work_mem`, `max_parallel_workers_per_gather`, `temp_file_limit` e `idle_in_transaction_session_timeout` | Limites aplicados e verificados antes da carga | P0 |
| 22.3 | Rampa gradual | Executar níveis de 1, 2, 4, 8 e 12 utilizadores | Cada nível é validado antes de avançar | P1 |
| 22.4 | Travão por reinício | Monitorizar reinício/crash da BD | Teste aborta imediatamente se a BD reiniciar | P0 |
| 22.5 | Travão por ligações | Monitorizar ligações ativas e limite definido | Teste aborta antes de esgotar o limite | P0 |
| 22.6 | Travão por erros | Monitorizar taxa de erro | Teste aborta se os erros ultrapassarem 20% ou o limite aprovado, se mais restritivo | P0 |
| 22.7 | Diagnóstico isolado | Executar um pedido de cada vez antes de aumentar concorrência | Causa de latência pode ser isolada | P1 |
| 22.8 | Variação de parâmetros | Alternar filtros, cursores e consultas | Medição não depende apenas de cache quente | P1 |
| 22.9 | Cliente de carga | Monitorizar keep-alive, timeouts e erros de ligação | Falhas do cliente não são confundidas com falhas da API; repetir uma vez após reconexão quando apropriado | P2 |
| 22.10 | Pós-carga | Reduzir carga e observar recuperação | Serviço regressa ao estado normal e não ficam transações/pedidos presos | P1 |

**Condições de interrupção obrigatórias:** reinício da BD, ultrapassagem do limiar de ligações, taxa de erro superior a 20% (ou limite mais restritivo), consumo de recursos acima do aprovado ou impacto em outros serviços. Não executar testes de stress em produção sem aprovação formal e janela específica.

---

## Critérios adicionais de aceitação — paginação e desempenho

1. A paginação de listas é exclusivamente por cursor/keyset; `OFFSET`/`skip` não é suportado nos endpoints abrangidos.
2. O cursor é opaco, validado e baseado numa ordenação total e estável que termina numa chave única.
3. O limite máximo por endpoint é aplicado no servidor; valores acima do máximo são rejeitados com HTTP 422.
4. Por omissão, o total é incluído para compatibilidade (`include_count=true`); `include_count=false` omite `total_count` e usa `has_more`/`next_cursor` sem executar COUNT.
5. O cenário de desempenho com 1 milhão de registos por tabela relevante é executado numa BD de teste isolada.
6. Cache e vistas materializadas são validadas quanto a equivalência, invalidação, atualização e fallback, quando aplicáveis.
7. Migrações Alembic, índices e vistas são testados em ambiente descartável antes da entrega.
8. Testes de carga usam rampa gradual, limites e condições automáticas de interrupção.




## Critérios de aceitação global

O projecto é **operacional** quando:

1. ✅ **100% dos P0 passam** (bloqueantes — qualquer falha P0 bloqueia release).
2. ✅ Fases 0–3 passam sem erros.
3. ✅ Fases 4–6 passam (categorias + atribuição + auditoria).
4. ✅ Fase 7 passa (classificação de segurança com ownership e validação de enums PT).
5. ✅ Fases 8–9 passam (infraestrutura de rede com cascade + reflexo no `/hosts`).
6. ✅ Fases 10–11 passam (histórico + vulnerabilidades).
7. ✅ **Fase 14** passa (edição unificada multi-source com falha parcial reportada).
8. ✅ **Fase 15** passa (promoção nmap-only idempotente).
9. ✅ **Fase 16** passa (search pré-paginação, combinável com outros filtros e paginação por cursor).
10. ✅ Todos os ownership checks 🔒 (2.5, 2.10, 3.8, 3.9, 5.7, 6.4, 6.7, 7.6, 7.7, 8.9–8.11, 10.4, 10.7, 10.10, 14.9) devolvem HTTP 403 ou 404 conforme política de ocultação; dados inalterados.
11. ✅ Nenhum teste devolve HTTP 500 não previsto.
12. ✅ ≥ 90% dos P1 passam; ≥ 80% dos P2.
13. ✅ Fases 19–22 passam, incluindo o cenário de 1 milhão de registos, regressão SQL/cache, migrações e salvaguardas de carga.

## Ordem mínima de execução

```
Setup → 0 → 1 → 2 → 3 → 4 → 5 → 6 → 7 → 8 → 9 → 10 → 11 → 12 → 13 → 14 → 15 → 16 → 17 → 18 → 19 → 20 → 21 → 22 → Teardown
```

- Fases 4–7 podem correr em paralelo após fase 1.
- Fase 9 depende de 8 (assets de rede criados para validar cascade).
- Fases 10–12 são independentes entre si após fase 1.
- **Fases 14–17 dependem de 1, 7 e 8** (precisam de assets editáveis e de info de rede/classificação existente para validar consistência).
- Fase 18 só precisa de 0.
- Fases 19–22 exigem ambiente isolado, dataset representativo e limites aprovados; a Fase 21 exige BD descartável para migrações.

## Matriz de cobertura (feature → fase)

| Feature | Fases |
|---|---|
| Listagem / paginação / filtros | 1, 16 |
| Estado & VIP | 2 |
| Notification time | 3 |
| Categorias (sistema/cliente/atribuição) | 4, 5, 6 |
| Classificação de segurança | 7, 14 |
| Infraestrutura de rede (assets + catálogo) | 8, 9, 14 |
| Histórico (logs/storage/events) | 10 |
| Vulnerabilidades | 11 |
| Index pattern | 12 |
| **Edição unificada multi-source** | **14** |
| **Promoção nmap-only** | **15** |
| **Pesquisa `?search`** | **16** |
| **Concorrência / idempotência** | **17** |
| Ownership (transversal) | 2, 3, 5, 6, 7, 8, 10, 14 |
| Segurança especializada | [security-test-plan-revisado.md](security-test-plan-revisado.md) |
| Recomendações técnicas de API | [recomendacoes_api_eficiente-revisado.md](recomendacoes_api_eficiente-revisado.md) |
| Contratos / OpenAPI | 0, 18 |
| Desempenho com 1 milhão de registos | 19 |
| SQL, índices, agregações e cache | 20 |
| Migrações Alembic, índices e vistas | 21 |
| Carga controlada e salvaguardas | 22 |

## Notas operacionais

- Usar um cliente de teste isolado (`<CLIENT>=test-<data>`) para não interferir com dados de produção.
- Os testes de ownership requerem um `<HOSTNAME>` que pertença ao `<CLIENT>` e não a `<OUTRO>`.
- Para obter um `<ASSET_ID>` válido: `GET /hosts/<CLIENT>` → campo `id` do primeiro asset com `id != null`.
- Para `<NMAP_HOST>`: `GET /hosts/<CLIENT>` e procurar um asset com `sources == ["nmap"]` e `id == null`.
- **Encoding:** ao testar enums com acentos (`Até 12H`, `Médio`, `Crítico`) via curl, gravar o JSON num ficheiro e usar `--data @ficheiro.json` para evitar corrupção de caracteres na shell.
- A promoção nmap-only é **destrutiva-leve**: cria linha real em agent_control. Em ambiente de teste, anotar os `asset_id` promovidos para limpeza no teardown.
- Cleanup após testes: apagar categorias custom, remover info de rede de teste, apagar classificações de teste, restaurar `status`/`vip`, e remover assets promovidos da Fase 15.


## Decisões técnicas pendentes

| Tema | Estado | Ação necessária |
|---|---|---|
| Nome da unit systemd | PENDENTE | Confirmar o nome real da unit instalada; até lá usar `<SERVICE_UNIT>` nos testes. |
| Autenticação por endpoint | PENDENTE | Inventariar endpoints e confirmar Basic, Bearer/Keycloak ou ambos; preencher a matriz antes de executar testes autenticados. |
| Contrato PATCH de `/status` | PENDENTE DE VALIDAÇÃO | Confirmar no código/OpenAPI o path, o schema do body e o código de resposta. A regra aprovada é que GET não escreve e PATCH é o método de alteração. |
| Respostas de ownership | DEFINIDO | HTTP 403 para falta de permissão; HTTP 404 quando se pretende ocultar a existência do recurso. Documentar a escolha por endpoint. |
| Paginação | DEFINIDO | Exclusivamente cursor/keyset; remover `OFFSET`/`skip`. |
| COUNT | DEFINIDO | `include_count=true` por omissão para compatibilidade; `include_count=false` omite `total_count` e utiliza `has_more`/`next_cursor`. |
