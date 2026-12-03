# Template de estrutura de projecto

Modelo reutilizável para projetos de API ou serviços standalone em Python, com configuração externa e deploy em servidor próprio. Adaptar a estrutura ao projeto, às dependências e ao método de distribuição (Debian, Docker ou outro).

```
<nome-do-projecto>/
├── README.md                    # o que é, endpoints/comandos principais, como correr, auth
├── <ficheiro-de-requisitos>.pdf # requisitos originais do cliente/negócio (se existir)
├── pytest.ini                   # configuração dos testes
├── .gitignore
├── creds.txt                    # credenciais locais; nunca versionar
│
├── conf/
│   ├── config.example.json      # template da configuração real (nunca comitar a real)
│   ├── requirements.txt         # dependências de produção
│   └── requirements-dev.txt     # + dependências de teste/lint
│
├── deb/                         # empacotamento para deploy (adaptar ao alvo: deb, docker, etc.)
│   ├── build.sh                 # script local de build; ignorado pelo Git
│   ├── control
│   ├── preinst / postinst / prerm
│   └── systemd/<nome>.service
│
├── docs/
│   ├── api.md                   # referência completa de endpoints/contratos
│   ├── escopo.md                # o que está fora do âmbito e porquê
│   ├── guia-consumidor.md       # guia para quem consome a API/serviço
│   ├── TEST_PLAN.md             # plano de testes adaptado ao projeto; ignorado pelo Git
│   ├── security-test-plan.md    # plano de testes de segurança; ignorado pelo Git
│   └── recomendacoes-api.md     # critérios técnicos de eficiência; ignorado pelo Git
│
├── migrations/                  # migrações versionadas (Alembic, quando aplicável)
│
├── scripts/                     # ferramentas operacionais (gerar tokens, etc.)
│   └── gerar_token.py
│
├── src/
│   ├── config.py                # DEFAULTS + leitura do ficheiro de config (nunca falha a importar)
│   ├── db.py                    # acesso à base (só leitura, se aplicável)
│   ├── serve.py                 # arranque do serviço (HTTP/HTTPS, bind, etc.)
│   └── api/
│       ├── main.py              # rotas/endpoints e autenticação
│       └── shape.py             # transformação/formatação das respostas
│
└── tests/
    ├── test_<modulo>.py         # um ficheiro por módulo de src/
    └── integration/             # testes contra dependências reais (ligados por ambiente/flag)
        └── conftest.py
```

## Convenções a manter

- **Configuração**: um `DEFAULTS` no código + ficheiro externo (`APP_CONFIG` ou outra variável de ambiente documentada
  aponta para ele); nada crítico é lido a import-time, para os testes poderem apontar para outro
  sítio.
- **Segredos protegidos**: não incluir credenciais reais no código, documentação, logs ou Git.
  Para tokens próprios de alta entropia que só precisam de ser verificados, guardar apenas um hash;
  para segredos que precisam de ser recuperados, utilizar armazenamento seguro. Não usar SHA-256
  simples para armazenar palavras-passe.
- **Scripts operacionais em `scripts/`**: standard library apenas quando possível, para correrem
  no servidor sem instalar nada extra.
- **`docs/escopo.md`**: documentar explicitamente o que fica de fora e por que motivo (limitação
  de dados, decisão de negócio), evita repetir a pergunta.
- **Testes sem a dependência real**: `db`/serviços externos simulados nos testes unitários;
  testes que precisam da coisa real vivem em `tests/integration/`.
- **README curto**: lista de endpoints/comandos, como correr localmente, e uma linha sobre
  autenticação — detalhe fica em `docs/`.

## Ficheiros excluídos do controlo de versões

Adicionar obrigatoriamente as seguintes entradas ao `.gitignore` na raiz do projeto:

```gitignore
/creds.txt
/docs/TEST_PLAN.md
/docs/security-test-plan.md
/docs/recomendacoes-api.md
/deb/build.sh
/build.sh
```

- `creds.txt` deve existir na raiz do projeto, com acesso restrito, e nunca ser incluído em commits, logs ou artefactos. Preferir um gestor de segredos quando disponível.
- Os três documentos de trabalho em `docs/` são locais ao projeto e não devem ser versionados.
- O script `build.sh` deve ser ignorado tanto na raiz como em `deb/`, conforme a localização utilizada pelo projeto. Documentar como o obter ou reconstruir, para não comprometer builds reproduzíveis.
- O `.gitignore` não remove ficheiros já rastreados pelo Git; verificar essa situação antes de qualquer alteração ao índice.

## Documentos complementares do framework

Os documentos seguintes servem de referência para elaborar os planos específicos de cada projeto.
Não copiar endpoints, credenciais, resultados históricos ou nomes de serviços de outro projeto.

| Documento | Finalidade |
|---|---|
| [Plano de Testes da API](https://raw.githubusercontent.com/micaeltavares2015-coder/framework_ia/refs/heads/main/TEST_PLAN-revisado.md) | Testes funcionais, integração, regressão e desempenho. |
| [Recomendações de API eficiente](https://raw.githubusercontent.com/micaeltavares2015-coder/framework_ia/refs/heads/main/recomendacoes_api_eficiente-revisado.md) | Paginação por cursor, SQL, cache, escalabilidade e migrações. |
| [Plano de Testes de Segurança](https://raw.githubusercontent.com/micaeltavares2015-coder/framework_ia/refs/heads/main/security-test-plan-revisado.md) | Validação de autenticação, autorização e controlos de segurança. |

## Alinhamento técnico

- GET exclusivamente de leitura; PATCH para alterações parciais.
- Acesso não autorizado: HTTP 403 ou 404 quando a política exige ocultar o recurso.
- OpenAPI com acesso controlado em desenvolvimento e staging, e restrito em produção.
- Paginação exclusivamente por cursor; COUNT opcional, com `include_count=true` por omissão.
- Validar desempenho com 1 milhão de registos em tabelas relevantes, em ambiente isolado, com limites e interrupção automática.
- Incluir regressões de SQL, cache e migrações quando aplicáveis.
- Separar testes unitários de testes de integração e manter referências entre os planos funcional e de segurança.
- Documentar o mecanismo de autenticação e o nome do serviço de cada projeto, sem assumir valores de outros sistemas.
