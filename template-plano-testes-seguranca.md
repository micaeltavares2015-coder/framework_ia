# Template --- Plano de Testes de Segurança

> **Instruções de utilização:** substituir os campos entre `[ ]` pelas
> informações do sistema em avaliação. Adaptar ou remover os testes que
> não se aplicam. Este documento é um modelo genérico e não representa
> uma avaliação já executada.

------------------------------------------------------------------------

## 0. Identificação do plano

  ---------------------------------------------------------------------------------------------------
  Campo                               Valor
  ----------------------------------- ---------------------------------------------------------------
  **Sistema / aplicação**             `[NOME_DO_SISTEMA]`

  **Responsável pelo sistema**        `[NOME / EQUIPA]`

  **Responsável pelos testes**        `[NOME / EQUIPA]`

  **Ambiente**                        `[DESENVOLVIMENTO / TESTE / STAGING / PRODUÇÃO AUTORIZADA]`

  **Alvo principal**                  `[URL / IP / DOMÍNIO / IDENTIFICADOR]`

  **Âmbito**                          `[APLICAÇÕES, APIs, COMPONENTES E FUNCIONALIDADES INCLUÍDAS]`

  **Fora do âmbito**                  `[SISTEMAS, SERVIÇOS OU ATIVIDADES EXCLUÍDOS]`

  **Tipo de teste**                   `[BLACK-BOX / GREY-BOX / WHITE-BOX]`

  **Data prevista**                   `[AAAA-MM-DD]`

  **Versão avaliada**                 `[VERSÃO / RELEASE / COMMIT]`

  **Estado do plano**                 `[RASCUNHO / APROVADO / EM EXECUÇÃO / CONCLUÍDO]`
  ---------------------------------------------------------------------------------------------------

### 0.1 Objetivo

Descrever o objetivo da avaliação, por exemplo:

`[IDENTIFICAR E VALIDAR VULNERABILIDADES, CONFIGURAÇÕES INSEGURAS, FALHAS DE AUTORIZAÇÃO E RISCOS PARA A CONFIDENCIALIDADE, INTEGRIDADE E DISPONIBILIDADE DO SISTEMA.]`

### 0.2 Âmbito e exclusões

**Incluído:** - `[COMPONENTE OU FUNCIONALIDADE 1]` -
`[COMPONENTE OU FUNCIONALIDADE 2]` -
`[API / INTERFACE / AUTENTICAÇÃO / BASE DE DADOS, SE APLICÁVEL]`

**Excluído:** - `[SISTEMAS EXTERNOS NÃO AUTORIZADOS]` -
`[TESTES DE CARGA OU DESTRUTIVOS NÃO APROVADOS]` - `[OUTRAS EXCLUSÕES]`

### 0.3 Regras de execução e autorização

-   Obter autorização explícita do responsável pelo sistema antes de
    iniciar os testes.
-   Executar os testes apenas nos alvos e ambientes autorizados.
-   Definir previamente a janela de execução e os contactos para
    incidentes.
-   Não executar testes destrutivos sem aprovação específica e plano de
    recuperação.
-   Não recolher, divulgar ou alterar dados reais desnecessariamente.
-   Registar pedidos, respostas, evidências, horários e ferramentas
    utilizadas.
-   Interromper os testes se forem observados impactos não previstos na
    disponibilidade ou integridade dos dados.

**Janela autorizada:** `[DATA / HORA / FUSO HORÁRIO]`\
**Contacto para interrupção:** `[NOME / CONTACTO]`\
**Critérios para parar os testes:** `[CRITÉRIOS]`

------------------------------------------------------------------------

## 1. Pré-requisitos

### 1.1 Contas e permissões de teste

  ----------------------------------------------------------------------------------------------------
  Conta / perfil            Permissões esperadas                   Objetivo da       Disponível
                                                                   utilização        
  ------------------------- -------------------------------------- ----------------- -----------------
  `[UTILIZADOR_ADMIN]`      `[ADMINISTRADOR]`                      Validar operações `[SIM/NÃO]`
                                                                   privilegiadas     

  `[UTILIZADOR_NORMAL]`     `[UTILIZADOR PADRÃO]`                  Validar acesso    `[SIM/NÃO]`
                                                                   normal            

  `[UTILIZADOR_RESTRITO]`   `[SEM PERMISSÕES / ACESSO LIMITADO]`   Validar controlos `[SIM/NÃO]`
                                                                   de acesso         

  `[OUTRA_CONTA]`           `[PERFIL]`                             `[FINALIDADE]`    `[SIM/NÃO]`
  ----------------------------------------------------------------------------------------------------

Não inserir palavras-passe, tokens ou outros segredos neste documento.
Registar apenas a localização segura onde as credenciais de teste podem
ser obtidas.

### 1.2 Ferramentas

  Ferramenta       Finalidade       Versão / observações
  ---------------- ---------------- ----------------------
  `[FERRAMENTA]`   `[FINALIDADE]`   `[VERSÃO]`
  `[FERRAMENTA]`   `[FINALIDADE]`   `[VERSÃO]`
  `[FERRAMENTA]`   `[FINALIDADE]`   `[VERSÃO]`

### 1.3 Dependências e condições iniciais

-   [ ] Ambiente de teste disponível.
-   [ ] Autorização formal registada.
-   [ ] Contas e permissões preparadas.
-   [ ] Dados de teste disponíveis.
-   [ ] Backups ou procedimento de recuperação confirmados, quando
    aplicável.
-   [ ] Logs e monitorização acessíveis.
-   [ ] Limites de utilização e janela de testes definidos.
-   [ ] Contactos técnicos e de emergência identificados.

------------------------------------------------------------------------

## 2. Classificação da severidade

  -----------------------------------------------------------------------
  Severidade                          Critério
  ----------------------------------- -----------------------------------
  **CRITICAL**                        Comprometimento grave do sistema,
                                      exposição significativa de dados ou
                                      possibilidade de controlo não
                                      autorizado com impacto elevado.

  **HIGH**                            Vulnerabilidade com impacto elevado
                                      ou exploração relativamente
                                      simples, afetando dados, acessos ou
                                      operações importantes.

  **MEDIUM**                          Vulnerabilidade com impacto ou
                                      condições de exploração moderados.

  **LOW**                             Falha de impacto limitado ou que
                                      exige condições específicas para
                                      ser explorada.

  **INFO**                            Observação técnica ou oportunidade
                                      de melhoria sem vulnerabilidade
                                      diretamente demonstrada.
  -----------------------------------------------------------------------

A classificação final deve considerar o impacto, a probabilidade de
exploração, a exposição do sistema e os controlos existentes.

------------------------------------------------------------------------

## 3. Metodologia e fases de teste

### Fase 1 --- Infraestrutura e configuração

  -----------------------------------------------------------------------------
  ID                Teste             Objetivo            Resultado esperado
  ----------------- ----------------- ------------------- ---------------------
  SEC-001           TLS e transporte  Verificar se as     Ligações e
                    seguro            comunicações        certificados
                                      sensíveis estão     configurados de
                                      protegidas.         acordo com a política
                                                          definida.

  SEC-002           Cabeçalhos HTTP   Verificar a         Cabeçalhos adequados
                                      presença e          ao tipo de aplicação.
                                      configuração dos    
                                      cabeçalhos de       
                                      segurança           
                                      aplicáveis.         

  SEC-003           Host e forwarded  Verificar se        Cabeçalhos não
                    headers           cabeçalhos          confiáveis não
                                      fornecidos pelo     alteram decisões
                                      cliente influenciam sensíveis.
                                      indevidamente URLs, 
                                      redirecionamentos   
                                      ou decisões de      
                                      segurança.          

  SEC-004           Exposição de      Identificar         Apenas serviços
                    serviços          serviços, portas e  autorizados e
                                      interfaces expostos necessários estão
                                      sem necessidade.    acessíveis.

  SEC-005           Endpoints de      Verificar a         Acesso limitado de
                    diagnóstico       exposição de        acordo com a política
                                      documentação,       definida.
                                      métricas, health    
                                      checks e interfaces 
                                      administrativas.    

  SEC-006           Informação da     Verificar exposição Informação sensível
                    infraestrutura    de versões,         não é exposta
                                      caminhos internos,  desnecessariamente.
                                      tecnologias e       
                                      configurações.      

  SEC-007           Segredos e        Verificar a         Segredos protegidos e
                    configuração      presença de         fora dos locais
                                      credenciais ou      públicos ou
                                      segredos em código, versionados.
                                      repositórios, logs  
                                      e artefactos.       
  -----------------------------------------------------------------------------

### Fase 2 --- Aplicação e autenticação

  ------------------------------------------------------------------------
  ID                Teste             Objetivo           Resultado
                                                         esperado
  ----------------- ----------------- ------------------ -----------------
  SEC-101           Autenticação      Validar os         Apenas
                                      mecanismos de      utilizadores
                                      autenticação e     válidos conseguem
                                      rejeição de        autenticar-se.
                                      credenciais        
                                      inválidas.         

  SEC-102           Tokens e sessões  Validar            Tokens e sessões
                                      assinatura,        são validados
                                      expiração,         segundo a
                                      emissor,           política
                                      audiência,         definida.
                                      renovação e        
                                      revogação, quando  
                                      aplicável.         

  SEC-103           CORS              Verificar se as    Apenas origens
                                      origens, métodos e autorizadas são
                                      cabeçalhos         aceites.
                                      permitidos estão   
                                      limitados.         

  SEC-104           Injeção           Avaliar o          Entradas não
                                      tratamento de      permitem alterar
                                      entradas em        a execução ou a
                                      consultas,         consulta
                                      comandos e outros  pretendida.
                                      interpretadores.   

  SEC-105           SSRF              Verificar se       Destinos externos
                                      entradas           e internos são
                                      controladas pelo   controlados por
                                      utilizador         regras
                                      conseguem alterar  explícitas.
                                      destinos de        
                                      pedidos efetuados  
                                      pelo servidor.     

  SEC-106           Path traversal    Verificar se       O acesso
                                      parâmetros         permanece
                                      permitem aceder a  limitado aos
                                      ficheiros ou       recursos
                                      diretórios fora da previstos.
                                      área autorizada.   

  SEC-107           Upload de         Validar tipo,      Apenas ficheiros
                    ficheiros         tamanho, conteúdo, permitidos são
                                      nome e destino dos aceites e
                                      ficheiros          armazenados em
                                      enviados.          segurança.

  SEC-108           Gestão de erros   Verificar se as    Mensagens
                                      respostas revelam  externas não
                                      stack traces,      expõem informação
                                      consultas,         sensível.
                                      caminhos ou        
                                      detalhes internos. 
  ------------------------------------------------------------------------

### Fase 3 --- Base de dados e proteção de informação

  -----------------------------------------------------------------------
  ID                Teste             Objetivo          Resultado
                                                        esperado
  ----------------- ----------------- ----------------- -----------------
  SEC-201           SQL Injection     Verificar se os   As entradas são
                                      parâmetros são    tratadas como
                                      tratados de forma dados e não
                                      segura nas        alteram a
                                      consultas à base  estrutura das
                                      de dados.         consultas.

  SEC-202           NoSQL / pesquisa  Verificar se      Consultas mantêm
                                      entradas          o âmbito e a
                                      conseguem         estrutura
                                      manipular         previstos.
                                      consultas em      
                                      motores de        
                                      pesquisa ou bases 
                                      de dados NoSQL.   

  SEC-203           Acesso a dados    Verificar se cada Não existe acesso
                                      perfil acede      indevido a dados
                                      apenas aos dados  de outros
                                      autorizados.      utilizadores ou
                                                        entidades.

  SEC-204           Exposição de      Verificar         Dados sensíveis
                    dados sensíveis   respostas,        são minimizados e
                                      exports, logs e   protegidos.
                                      ficheiros         
                                      gerados.          

  SEC-205           Operações e       Verificar         Operações
                    transações        consistência e    respeitam as
                                      autorização nas   regras de negócio
                                      operações de      e os controlos de
                                      leitura e         acesso.
                                      escrita.          

  SEC-206           Consultas         Avaliar limites e Existem limites e
                    dispendiosas      proteção contra   mecanismos de
                                      consultas que     proteção
                                      possam consumir   adequados.
                                      recursos          
                                      excessivos.       
  -----------------------------------------------------------------------

### Fase 4 --- Autorização e lógica de negócio

  -----------------------------------------------------------------------
  ID                Teste             Objetivo          Resultado
                                                        esperado
  ----------------- ----------------- ----------------- -----------------
  SEC-301           IDOR / acesso     Verificar se a    O utilizador
                    entre             alteração de      apenas acede aos
                    utilizadores ou   identificadores   recursos a que
                    organizações      permite aceder a  tem direito.
                                      recursos de       
                                      terceiros.        

  SEC-302           RBAC / permissões Verificar se as   Operações não
                                      operações         autorizadas são
                                      respeitam os      rejeitadas.
                                      perfis e          
                                      permissões        
                                      atribuídos.       

  SEC-303           CSRF              Verificar se      Operações
                                      operações com     sensíveis exigem
                                      efeitos são       método e proteção
                                      protegidas contra adequados.
                                      pedidos           
                                      originados por    
                                      terceiros.        

  SEC-304           Brute force       Verificar a       Tentativas
                                      existência de     abusivas são
                                      limites para      limitadas e
                                      tentativas        monitorizadas.
                                      repetidas de      
                                      autenticação.     

  SEC-305           Rate limiting     Verificar limites O sistema limita
                                      de pedidos por    utilização
                                      utilizador,       excessiva de
                                      origem ou         forma controlada.
                                      operação.         

  SEC-306           Enumeração de     Verificar se as   As respostas não
                    utilizadores      respostas         revelam
                                      permitem          informação
                                      identificar       desnecessária.
                                      contas válidas.   

  SEC-307           Race conditions   Verificar a       Não ocorrem
                                      consistência de   duplicações ou
                                      operações         estados
                                      concorrentes      inconsistentes.
                                      sobre o mesmo     
                                      recurso.          

  SEC-308           Validação do      Verificar se é    As operações
                    fluxo de negócio  possível          respeitam a
                                      contornar etapas  sequência e as
                                      ou regras         condições
                                      funcionais.       definidas.
  -----------------------------------------------------------------------

### Fase 5 --- Disponibilidade e resiliência

  ------------------------------------------------------------------------
  ID                Teste             Objetivo          Resultado esperado
  ----------------- ----------------- ----------------- ------------------
  SEC-401           Limites de carga  Verificar o       O sistema mantém
                                      comportamento     níveis de serviço
                                      dentro dos        aceitáveis.
                                      limites de carga  
                                      aprovados.        

  SEC-402           Timeouts          Verificar se      Pedidos não ficam
                                      pedidos e         bloqueados
                                      dependências têm  indefinidamente.
                                      limites de        
                                      espera.           

  SEC-403           Dependências      Verificar o       O sistema falha de
                    indisponíveis     comportamento     forma controlada e
                                      quando serviços   recupera
                                      externos deixam   corretamente.
                                      de responder.     

  SEC-404           Concorrência      Avaliar o         Não existem falhas
                                      comportamento com de integridade ou
                                      pedidos           degradação não
                                      concorrentes      controlada.
                                      dentro do perfil  
                                      de carga          
                                      aprovado.         
  ------------------------------------------------------------------------

**Nota:** testes de carga, stress ou negação de serviço devem ter
autorização, limites, ambiente e janela próprios. Não executar contra
sistemas de terceiros ou produção sem aprovação específica.

------------------------------------------------------------------------

## 4. Ficha detalhada de cada teste

Duplicar esta secção para cada caso de teste que necessite de registo
individual.

### `[ID_DO_TESTE]` --- `[NOME_DO_TESTE]`

  ----------------------------------------------------------------------------------------------
  Campo                               Descrição
  ----------------------------------- ----------------------------------------------------------
  **Objetivo**                        `[O QUE SE PRETENDE VALIDAR]`

  **Componente / endpoint**           `[COMPONENTE OU ENDPOINT]`

  **Pré-condições**                   `[CONTAS, PERMISSÕES, CONFIGURAÇÃO E DADOS NECESSÁRIOS]`

  **Ferramentas**                     `[FERRAMENTAS UTILIZADAS]`

  **Severidade potencial**            `[CRITICAL / HIGH / MEDIUM / LOW / INFO]`
  ----------------------------------------------------------------------------------------------

**Passos de execução:** 1. `[PASSO 1]` 2. `[PASSO 2]` 3. `[PASSO 3]`

**Entrada ou cenário de teste:**

``` text
[INSERIR AQUI O PEDIDO, PARÂMETROS OU CENÁRIO AUTORIZADO]
```

**Resultado esperado (PASS):**

`[DESCREVER O COMPORTAMENTO SEGURO ESPERADO]`

**Indicador de falha (FAIL):**

`[DESCREVER O COMPORTAMENTO QUE INDICA UMA POSSÍVEL VULNERABILIDADE]`

**Resultado observado:** `[PASS / FAIL / N/A / NÃO TESTADO]`

**Evidências:**
`[REFERÊNCIA A LOGS, PEDIDOS, RESPOSTAS, CAPTURAS OU FICHEIROS]`

**Observações:** `[NOTAS TÉCNICAS]`

------------------------------------------------------------------------

## 5. Matriz de cobertura

  --------------------------------------------------------------------------------------
  Fase                    Casos        Casos       PASS       FAIL        N/A        Não
                      previstos   executados                                    testados
  ----------------- ----------- ------------ ---------- ---------- ---------- ----------
  Infraestrutura e        `[N]`        `[N]`      `[N]`      `[N]`      `[N]`      `[N]`
  configuração                                                                

  Aplicação e             `[N]`        `[N]`      `[N]`      `[N]`      `[N]`      `[N]`
  autenticação                                                                

  Base de dados e         `[N]`        `[N]`      `[N]`      `[N]`      `[N]`      `[N]`
  informação                                                                  

  Autorização e           `[N]`        `[N]`      `[N]`      `[N]`      `[N]`      `[N]`
  lógica de negócio                                                           

  Disponibilidade e       `[N]`        `[N]`      `[N]`      `[N]`      `[N]`      `[N]`
  resiliência                                                                 

  **Total**               `[N]`        `[N]`      `[N]`      `[N]`      `[N]`      `[N]`
  --------------------------------------------------------------------------------------

------------------------------------------------------------------------

## 6. Registo de resultados

  ---------------------------------------------------------------------------------------------
  ID            Teste       Resultado           Evidência        Severidade       Observações
                                                                 confirmada       
  ------------- ----------- ------------------- ---------------- ---------------- -------------
  `[SEC-001]`   `[NOME]`    `[PASS/FAIL/N/A]`   `[REFERÊNCIA]`   `[SEVERIDADE]`   `[NOTAS]`

  `[SEC-002]`   `[NOME]`    `[PASS/FAIL/N/A]`   `[REFERÊNCIA]`   `[SEVERIDADE]`   `[NOTAS]`

  `[SEC-003]`   `[NOME]`    `[PASS/FAIL/N/A]`   `[REFERÊNCIA]`   `[SEVERIDADE]`   `[NOTAS]`
  ---------------------------------------------------------------------------------------------

### 6.1 Resumo da execução

-   **Total de testes previstos:** `[N]`
-   **Total de testes executados:** `[N]`
-   **Testes aprovados:** `[N]`
-   **Testes com falha:** `[N]`
-   **Testes não aplicáveis:** `[N]`
-   **Testes não executados:** `[N]`
-   **Limitações encontradas:** `[DESCRIÇÃO]`

------------------------------------------------------------------------

## 7. Registo de vulnerabilidades e recomendações

  ----------------------------------------------------------------------------------------------------------
  ID             Vulnerabilidade / Severidade       Componente       Evidência        Recomendação
                 achado                             afetado                           
  -------------- ----------------- ---------------- ---------------- ---------------- ----------------------
  `[VULN-001]`   `[DESCRIÇÃO]`     `[SEVERIDADE]`   `[COMPONENTE]`   `[REFERÊNCIA]`   `[AÇÃO RECOMENDADA]`

  `[VULN-002]`   `[DESCRIÇÃO]`     `[SEVERIDADE]`   `[COMPONENTE]`   `[REFERÊNCIA]`   `[AÇÃO RECOMENDADA]`
  ----------------------------------------------------------------------------------------------------------

### 7.1 Plano de correção

  -------------------------------------------------------------------------------------------------------------
  Prioridade     Achado       Ação de        Dependências       Responsável       Estimativa       Estado
                              correção                                                             
  -------------- ------------ -------------- ------------------ ----------------- ---------------- ------------
  `[P0/P1/P2]`   `[ACHADO]`   `[CORREÇÃO]`   `[DEPENDÊNCIAS]`   `[RESPONSÁVEL]`   `[HORAS/DIAS]`   `[ESTADO]`

  -------------------------------------------------------------------------------------------------------------

### 7.2 Reteste

  -------------------------------------------------------------------------------------------------
  ID do achado   Versão       Data do     Resultado       Evidência        Estado final
                 corrigida    reteste                                      
  -------------- ------------ ----------- --------------- ---------------- ------------------------
  `[VULN-001]`   `[VERSÃO]`   `[DATA]`    `[PASS/FAIL]`   `[REFERÊNCIA]`   `[RESOLVIDO/PENDENTE]`

  -------------------------------------------------------------------------------------------------

------------------------------------------------------------------------

## 8. Priorização e conclusão

### 8.1 Ordem de execução das correções

1.  `[CORREÇÕES CRITICAL]`
2.  `[CORREÇÕES HIGH]`
3.  `[CORREÇÕES MEDIUM]`
4.  `[CORREÇÕES LOW]`
5.  `[MELHORIAS INFO]`

### 8.2 Conclusão

`[RESUMIR O ESTADO DE SEGURANÇA, OS PRINCIPAIS RISCOS, AS LIMITAÇÕES DOS TESTES E AS AÇÕES RECOMENDADAS.]`

### 8.3 Aprovação

  -----------------------------------------------------------------------------
  Papel             Nome              Data              Aprovação
  ----------------- ----------------- ----------------- -----------------------
  Responsável       `[NOME]`          `[DATA]`          `[PENDENTE/APROVADO]`
  técnico                                               

  Responsável pelo  `[NOME]`          `[DATA]`          `[PENDENTE/APROVADO]`
  sistema                                               

  Responsável pela  `[NOME]`          `[DATA]`          `[PENDENTE/APROVADO]`
  segurança                                             
  -----------------------------------------------------------------------------

------------------------------------------------------------------------

## 9. Histórico de versões

  Versão       Data       Autor       Alterações
  ------------ ---------- ----------- ---------------------
  `0.1`        `[DATA]`   `[AUTOR]`   Criação do template
  `[VERSÃO]`   `[DATA]`   `[AUTOR]`   `[DESCRIÇÃO]`
