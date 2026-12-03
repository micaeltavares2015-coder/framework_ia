# Diretrizes e Regras de Desenvolvimento

Estas diretrizes devem ser respeitadas durante todo o processo de análise, desenvolvimento, manutenção e evolução dos projetos.

## 1. Git e gestão do repositório

- Adicionar sempre a pasta `.claude/` ao ficheiro `.gitignore`.
- Nunca executar `git commit` ou `git push` sem solicitar previamente autorização.
- Nunca adicionar `Co-authored-by` às mensagens dos commits.
- Garantir que ficheiros com informações sensíveis, credenciais ou configurações privadas não são incluídos no controlo de versões.
- Garantir que os seguintes ficheiros estão incluídos no `.gitignore`:

```gitignore
.claude/
/creds.txt
/docs/TEST_PLAN.md
/docs/security-test-plan.md
/docs/recomendacoes-api.md
/build.sh
/deb/build.sh
```

## 2. Gestão de agentes de IA

- Solicitar sempre autorização antes de iniciar qualquer agente.
- Garantir que existe um mecanismo de acompanhamento (*tracking*) da execução de cada agente.
- O acompanhamento deve permitir identificar:
  - A tarefa em execução.
  - O estado atual.
  - O progresso da execução.
  - As ações realizadas.
  - Os resultados obtidos.
  - Os erros ou bloqueios encontrados.
- Não iniciar agentes cuja execução não possa ser acompanhada.

## 3. Qualidade e desenvolvimento de software

- Não utilizar emojis no código-fonte, comentários ou mensagens técnicas.
- Privilegiar código simples, organizado, legível e de fácil manutenção.
- Evitar duplicação de código e complexidade desnecessária.
- Garantir uma separação clara de responsabilidades entre módulos.
- Quando a implementação de testes unitários for explicitamente solicitada, incluir sempre cenários de indisponibilidade das plataformas e serviços externos dos quais o sistema depende.
- Considerar cenários de timeout, falhas de ligação, respostas inválidas e indisponibilidade de dependências externas.

## 4. Bases de dados e migrações

- Em projetos Python que utilizem bases de dados relacionais, utilizar sempre a biblioteca **Alembic** para gerir as migrações do esquema.
- Todas as alterações à estrutura da base de dados, incluindo tabelas, índices, constraints e vistas, devem ser versionadas através de migrações.
- Sempre que o projeto possuir uma base de dados, manter um ficheiro `.sql` completo e atualizado, contendo a estrutura necessária para a sua criação.
- Garantir a consistência entre o ficheiro `.sql` e as migrações existentes.
- Solicitar autorização antes de executar migrações ou operações sobre bases de dados.
- Nunca alterar ou eliminar dados sem confirmação prévia.
- Considerar sempre o impacto das consultas SQL no desempenho e na integridade dos dados.

## 5. Gestão de credenciais e configurações

### 5.1. Credenciais

- O ficheiro `creds.txt`, localizado na raiz do projeto, constitui a referência central local para as credenciais de acesso.
- Sempre que for necessário aceder a um serviço, servidor, plataforma, API ou base de dados, verificar primeiro se as respetivas credenciais existem no `creds.txt`.
- Sempre que forem fornecidas novas credenciais, adicioná-las ao ficheiro `creds.txt`.
- Caso o ficheiro não exista, criá-lo na raiz do projeto.
- Garantir que o `creds.txt` está sempre incluído no `.gitignore` e possui permissões de acesso restritas.
- Nunca colocar credenciais diretamente no código-fonte.
- Nunca expor credenciais em logs, commits, documentação ou mensagens de erro.
- Utilizar mecanismos seguros de armazenamento de segredos sempre que disponíveis.

### 5.2. Configuração

- Manter sempre pelo menos um dos seguintes ficheiros de exemplo:
  - `.env.example`
  - `config.example.json`
- Os ficheiros de exemplo devem conter todos os parâmetros necessários à configuração do projeto, sem incluir credenciais reais.
- Centralizar a leitura e gestão das configurações.
- Evitar valores de configuração definidos diretamente no código.
- Validar as configurações obrigatórias durante o arranque da aplicação.

## 6. APIs, desempenho e escalabilidade

- Durante o desenvolvimento de qualquer API, considerar sempre o desempenho num cenário com, pelo menos, **1 milhão de registos**.
- Utilizar exclusivamente paginação por cursor (*keyset pagination*) nas listagens paginadas.
- Não utilizar paginação baseada em `OFFSET`.
- Definir limites máximos para o número de registos devolvidos por pedido.
- Tornar a contagem total de registos opcional através de `include_count=false`, mantendo `include_count=true` por omissão.
- Utilizar operações GET exclusivamente para leitura.
- Utilizar PATCH para alterações parciais de recursos existentes.
- Garantir que os utilizadores apenas conseguem aceder aos recursos para os quais possuem autorização.
- Utilizar HTTP 403 quando o utilizador não possui autorização e HTTP 404 quando for necessário ocultar a existência do recurso.
- Considerar sempre:
  - Otimização de consultas SQL.
  - Utilização adequada de índices.
  - Consumo de CPU e memória.
  - Tempos de resposta.
  - Concorrência.
  - Pool de ligações à base de dados.
  - Cache e invalidação de cache.
  - Pré-agregação de dados, quando aplicável.
  - Volume de dados devolvido pela API.
- Medir o desempenho antes e depois de implementar otimizações.
- Garantir que as otimizações não alteram incorretamente os resultados funcionais.

## 7. Testes e cobertura de código

- Criar, alterar ou executar testes unitários apenas quando expressamente solicitado pelo utilizador. Não os incluir automaticamente nas tarefas de desenvolvimento.
- Quando forem solicitados testes unitários, lembrar o utilizador, de forma breve, da existência dos documentos `TEST_PLAN-revisado.md`, `security-test-plan-revisado.md` e `estrutura-template-revisado.md` e perguntar se pretende utilizar algum deles. O pedido de testes unitários não constitui, por si só, autorização para consultar esses documentos.
- Nos testes unitários solicitados, incluir cenários de falha das dependências externas.
- Separar os testes unitários dos testes de integração.
- Utilizar mocks ou mecanismos equivalentes nos testes unitários que dependam de serviços externos.
- Quando for explicitamente solicitada a execução de testes e a análise de cobertura (*coverage*), garantir uma cobertura mínima de **90%**.
- Não executar automaticamente a análise de cobertura sem solicitação do utilizador.
- Não criar testes sem valor funcional apenas para aumentar a percentagem de cobertura.
- Considerar testes de:
  - Funcionamento normal.
  - Validação de entradas.
  - Cenários negativos.
  - Autenticação e autorização.
  - Indisponibilidade de dependências.
  - Concorrência e idempotência.
  - Integridade dos dados.
  - Regressão.
  - Migrações de bases de dados.
  - Desempenho e escalabilidade.
- Os testes de carga devem utilizar ambientes e bases de dados isolados, com limites de recursos, aumento gradual da carga e critérios automáticos de interrupção.

## 8. Comunicação e confirmação de operações

- Distinguir claramente uma pergunta de uma afirmação ou instrução.
- Não interpretar automaticamente uma pergunta como autorização para executar uma ação.
- Quando existir alguma ambiguidade ou dúvida sobre a intenção do utilizador, solicitar esclarecimentos antes de avançar.
- Confirmar previamente qualquer operação que envolva acesso, criação, alteração ou eliminação de dados.
- Não assumir autorizações que não tenham sido explicitamente concedidas.
- Apresentar os riscos e impactos relevantes antes de executar operações sensíveis.
- Não apresentar resultados como confirmados quando não tiverem sido efetivamente validados.
- Comunicar limitações, erros e decisões técnicas relevantes.

## 9. Acessos SSH

- Utilizar sempre o **Plink** para estabelecer ligações e executar operações através de SSH.
- Caso o Plink não esteja disponível, utilizar o seguinte link para descarregar o executável: [plink.exe](https://raw.githubusercontent.com/micaeltavares2015-coder/framework_ia/refs/heads/main/plink.exe).
- Antes de executar o ficheiro descarregado, validar a sua origem e integridade (assinatura digital ou hash obtido de uma fonte de confiança).
- Consultar o ficheiro `creds.txt` antes de solicitar novas credenciais de acesso.
- Não executar operações destrutivas ou alterações em servidores remotos sem autorização prévia.
- Não expor credenciais SSH nos logs ou na documentação.
- Sempre que for necessário transferir múltiplos ficheiros/ativos de ou para um servidor remoto, compactá-los previamente num único arquivo (ex: `.tar.gz` ou `.zip`) antes do envio, em vez de os transferir individualmente.

## 10. Segurança e testes de segurança

- Consultar o plano de testes de segurança indicado na secção 12 apenas mediante solicitação explícita do utilizador. Esta restrição não dispensa o cumprimento das regras de segurança já definidas nestas diretrizes.
- Quando for solicitada a utilização do plano de segurança, adaptar os testes e critérios às características do projeto em desenvolvimento.
- Quando for solicitada a utilização do plano, descarregar e manter uma cópia local em `docs/security-test-plan.md`.
- Adicionar o ficheiro ao `.gitignore`, evitando a sua inclusão no repositório do projeto.
- Solicitar autorização antes de executar testes de segurança ativos.
- Garantir que os testes são executados exclusivamente nos sistemas e ambientes autorizados.
- Manter o plano de testes de segurança separado do plano de testes funcionais, estabelecendo referências cruzadas quando necessário.
- Não considerar uma vulnerabilidade confirmada sem evidências suficientes.
- Em caso de conflito entre as diretrizes de segurança e os requisitos do projeto, solicitar esclarecimentos antes de avançar.

## 11. Estilo de comunicação e respostas

- As respostas devem ser curtas e diretas, sem conteúdo desnecessário ou repetições.
- Utilizar listas apenas quando existirem três ou mais itens.
- Não incluir resumos no final das respostas.
- Não iniciar respostas com expressões como «Great!», «Sure!» ou «Of course!», nem os seus equivalentes.
- Não explicar antecipadamente o que será feito; executar diretamente as ações autorizadas.
- Adicionar comentários ao código apenas quando estritamente necessários.
- Não repetir o que o utilizador acabou de dizer.
- Preferir uma frase a um parágrafo, sempre que suficiente.
- Não narrar chamadas de ferramentas nem anunciar previamente a leitura de ficheiros.
- Utilizar títulos Markdown apenas quando a resposta possuir quatro ou mais secções.

## 12. Documentos de referência do framework

Os documentos seguintes complementam estas diretrizes. O documento de recomendações de eficiência da API deve ser consultado nas tarefas a que se aplica. Os planos de testes funcionais e de segurança e o template de estrutura só devem ser consultados, descarregados ou aplicados mediante solicitação explícita do utilizador.

Lembrar pontualmente o utilizador da existência destas três referências opcionais quando forem relevantes para a tarefa, sem as consultar automaticamente nem repetir o lembrete de forma desnecessária.

### 12.1. Estrutura e organização do projeto

**Referência:** [estrutura-template-revisado.md](https://raw.githubusercontent.com/micaeltavares2015-coder/framework_ia/refs/heads/main/estrutura-template-revisado.md)

**Finalidade:** definir a organização dos diretórios, código-fonte, configurações, documentação, scripts, testes, migrações, empacotamento e ficheiros excluídos do Git.

**Quando e como utilizar:**
- Consultar apenas quando o utilizador solicitar expressamente a utilização deste template, nomeadamente para criar ou reorganizar um projeto.
- Adaptar a estrutura à tecnologia, ao tipo de serviço e ao método de deploy utilizados, sem criar diretórios ou componentes desnecessários.
- Garantir a existência dos ficheiros obrigatórios, incluindo `creds.txt` na raiz, e respeitar as regras do `.gitignore`.
- Colocar as pastas `migrations/` e `scripts/` dentro de `src/` (ex: `src/migrations/`, `src/scripts/`), e não na raiz do projeto.

### 12.2. Plano de testes funcionais e de integração

**Referência:** [TEST_PLAN-revisado.md](https://raw.githubusercontent.com/micaeltavares2015-coder/framework_ia/refs/heads/main/TEST_PLAN-revisado.md)

**Finalidade:** definir os casos de teste, pré-condições, dependências, ordem de execução e critérios de aceitação das funcionalidades da API, incluindo operações CRUD, validação de entradas, autorização, paginação, integração, concorrência, idempotência, regressão, migrações e desempenho.

**Quando e como utilizar:**
- Consultar apenas quando o utilizador solicitar expressamente a utilização deste plano. Um pedido genérico de testes não autoriza automaticamente a sua consulta.
- Adaptar os casos de teste aos endpoints, recursos, regras de negócio e dependências reais do projeto; registar resultados, evidências e falhas quando os testes forem executados.
- Descarregar e manter o plano adaptado em `docs/TEST_PLAN.md`, incluído no `.gitignore`. Respeitar a secção 7 quanto à execução de testes, cobertura e testes de carga.

### 12.3. Recomendações de eficiência e desempenho da API

**Referência:** [recomendacoes_api_eficiente-revisado.md](https://raw.githubusercontent.com/micaeltavares2015-coder/framework_ia/refs/heads/main/recomendacoes_api_eficiente-revisado.md)

**Finalidade:** orientar o desenho e a otimização de APIs para grandes volumes de dados, abrangendo paginação por cursor, contagens opcionais, consultas SQL, índices, pré-agregação, cache, serialização, workers e pools de ligações.

**Quando e como utilizar:**
- Consultar antes de desenvolver ou alterar endpoints, consultas à base de dados ou mecanismos de processamento e cache.
- Aplicar os requisitos obrigatórios e avaliar as recomendações e opções de acordo com o contexto; medir antes e depois de otimizar e confirmar a equivalência dos resultados.
- Prever a validação de desempenho com 1 milhão de registos e testes de carga controlados, segundo as secções 6 e 7, sem criar ou executar testes unitários automaticamente. Manter a cópia local adaptada em `docs/recomendacoes-api.md`, incluída no `.gitignore`.

### 12.4. Plano de testes de segurança

**Referência:** [security-test-plan-revisado.md](https://raw.githubusercontent.com/micaeltavares2015-coder/framework_ia/refs/heads/main/security-test-plan-revisado.md)

**Finalidade:** orientar a identificação, validação e classificação de vulnerabilidades na infraestrutura HTTP, aplicação, autenticação, autorização, acesso a dados e lógica de negócio, incluindo o registo de evidências e recomendações de correção.

**Quando e como utilizar:**
- Consultar apenas quando o utilizador solicitar expressamente a utilização deste plano, incluindo em avaliações de segurança.
- Adaptar o âmbito e os casos de teste às características do projeto; manter referências cruzadas com o plano funcional e solicitar autorização antes de executar testes ativos, conforme a secção 10.
- Descarregar e manter o plano adaptado em `docs/security-test-plan.md`, incluído no `.gitignore`.

### 12.5. Regras de utilização das referências

- Não copiar endpoints, credenciais, resultados históricos ou nomes de serviços de outros projetos. As medições históricas são referências, não garantias de desempenho do projeto atual.
- Respeitar as classificações obrigatória, recomendada e opcional quando definidas nos documentos de referência. Em caso de conflito ou dúvida, solicitar esclarecimentos antes de avançar.
- Os lembretes sobre as três referências opcionais não constituem autorização para as consultar. Consultar os documentos não constitui autorização para executar testes ativos, alterar dados, lançar agentes ou realizar commits e pushes. As regras de autorização destas diretrizes continuam a aplicar-se.

## 13. Checkout do projecto

- Quando o utilizador solicitar o "checkout" do projecto, elaborar documentação detalhada do estado atual (docs).
- Nessa ocasião, remover os ficheiros de template/placeholder que tenham sido criados durante o desenvolvimento mas que não chegaram a ser utilizados ou preenchidos.

## 14. Cumprimento das diretrizes

- Estas diretrizes devem ser consultadas antes de iniciar qualquer tarefa de desenvolvimento.
- Nenhuma regra obrigatória deve ser ignorada sem autorização explícita do utilizador.
- Sempre que uma regra não for aplicável ao projeto, apresentar a respetiva justificação técnica.
- Em caso de conflito, ambiguidade ou impossibilidade de cumprimento de alguma diretriz, solicitar esclarecimentos antes de prosseguir.
