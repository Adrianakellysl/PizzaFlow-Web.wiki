# Especificação de Testes - PizzaFlow WEB (ISO/IEC 29119-3)

## 1. Introdução e Escopo
Este documento detalha a Especificação de Testes do front-end do sistema **PizzaFlow WEB**, focando na interface de usuário (React) e sua integração com a API REST. O escopo abrange os módulos: Login, Dashboard (Kanban), Novo Pedido e Histórico. O objetivo é garantir alta qualidade, rastreabilidade e cobertura exaustiva dos comportamentos esperados pela aplicação cliente.

## 2. Pré-condições e Pós-condições Globais

**Pré-condições Globais (PCG):**
- **PCG-01:** O ambiente de Front-End (React + Vite) deve estar em execução, acessível e sem erros de build.
- **PCG-02:** A API REST base deve estar acessível e rodando na versão compatível com o Front-end (exceto em casos de teste de indisponibilidade).
- **PCG-03:** Banco de dados populado com a massa de dados padrão de QA (usuários, catálogo de produtos e pedidos pré-existentes).

**Pós-condições Globais (PTG):**
- **PTG-01:** O estado visual da aplicação deve corresponder estritamente ao estado da persistência (banco de dados/API).
- **PTG-02:** Nenhuma ação de teste deve resultar em travamento silencioso ou loop infinito no front-end.

---

## 3. Critérios de Aprovação (Definition of Done - DoD)

Para que um caso de teste de interface seja considerado aprovado e a respectiva funcionalidade pronta (Done), os seguintes critérios devem ser integralmente atendidos:

- **DoD-01 (Integração):** O Front-end repassa corretamente as requisições à API, tratando *Status Codes* de sucesso (2xx) e erro (4xx, 5xx).
- **DoD-02 (Fidelidade de Mensagem):** Todas as mensagens de erro ou sucesso exibidas na interface devem ser **EXATAMENTE as retornadas pela API** no corpo da resposta HTTP, proibindo mensagens *hardcoded* no front-end para regras de negócio (salvo exceções de falha de rede/timeout).
- **DoD-03 (Feedback Visual):** O sistema deve fornecer feedback claro de carregamento (loading states, spinners, skeletons) durante o aguardo de qualquer requisição de rede que exceda 300ms.
- **DoD-04 (Proteção de Duplo Clique):** Botões de submissão de formulário devem entrar em estado `disabled` imediatamente após o clique para evitar duplicação de requisições.

---

## 4. Massa de Dados de Teste

A execução dos testes depende dos seguintes dados previamente inseridos e garantidos no ambiente de QA:

### 4.1. Usuários
| ID Interno | Tipo | Email | Senha | Cenário de Uso |
|---|---|---|---|---|
| USR-001 | Administrador | `admin@pizzaria.com` | `123456` | Login com sucesso, acessos totais. |
| USR-002 | Rejeitado| `bloqueado@pizzaflow.com` | `Senha123!` | Testes de acesso negado (401). |

### 4.2. Catálogo (Produtos)
| ID Produto | Nome | Preço | Estoque/Status |
|---|---|---|---|
| PROD-001 | Pizza Calabresa | R$ 40,00 | Disponível |
| PROD-002 | Refrigerante Cola 2L | R$ 10,00 | Disponível |
| PROD-003 | Pizza Marguerita | R$ 45,00 | Esgotado |

---

## 5. Matriz de Rastreabilidade

Relação direta entre Regras de Negócio (RN) e os Casos de Teste (CT) que as cobrem, garantindo que nenhum requisito fique sem validação.

| Regra de Negócio / Requisito | IDs de Casos de Teste Relacionados |
|---|---|
| **RN-01:** Autenticação obrigatória e por JWT. | CT-FE-LOGIN-001, CT-FE-LOGIN-003, CT-FE-LOGIN-006 |
| **RN-02:** Dashboard exibe pedidos em status em tempo real. | CT-FE-DASH-001, CT-FE-DASH-004, CT-FE-DASH-007 |
| **RN-03:** Regra de Transição: Recebido → Preparando → Pronto. | CT-FE-DASH-004, CT-FE-DASH-005, CT-FE-DASH-006 |
| **RN-04:** Pedido não pode ser criado sem itens. | CT-FE-PED-001 |
| **RN-05:** Fidelidade da mensagem da API no frontend. | CT-FE-LOGIN-003, CT-FE-DASH-005, CT-FE-PED-004 |

---

## 6. Casos de Teste

### 6.1. Módulo: Login e Autenticação
*Pré-condição específica:* Usuário não autenticado. Acesso à rota `/login`.

| ID | Prioridade | Objetivo | Entradas / Passos | Resultado Esperado |
|---|---|---|---|---|
| CT-FE-LOGIN-001 | Alta | Validar login com credenciais válidas. | 1. Inserir email "admin@pizzaria.com".<br>2. Inserir senha válida.<br>3. Clicar em "Entrar". | **UI:** Botão "Entrar" exibe spinner e fica `disabled`.<br>**Sucesso:** API retorna 200. Front-end salva token JWT.<br>**Visual:** Redirecionamento instantâneo para `/dashboard`. |
| CT-FE-LOGIN-002 | Média | Validar bloqueio de submissão (campos vazios). | 1. Deixar campos email e senha vazios.<br>2. Clicar em "Entrar". | **UI:** Requisição **não** é enviada. Sem loading.<br>**Visual:** Campos recebem borda vermelha e texto: "Campo obrigatório". |
| CT-FE-LOGIN-003 | Alta | Validar erro de credenciais inválidas (401). | 1. Inserir email correto e senha incorreta.<br>2. Clicar em "Entrar". | **UI:** Botão exibe loading e retorna ao estado habilitado.<br>**Visual:** Exibição da **mensagem EXATA retornada pela API** em Toast vermelho. Input de senha limpo com foco. |
| CT-FE-LOGIN-004 | Baixa | Validar erro de requisição mal formatada (400). | 1. Forçar envio sem email.<br>2. Submeter formulário. | **UI:** Botão sai do estado de loading após resposta.<br>**Visual:** Exibição da **mensagem EXATA retornada pela API**. |
| CT-FE-LOGIN-005 | Alta | Validar timeout ou API offline (Network Error / 500). | 1. Desligar rede ou derrubar API local.<br>2. Tentar login. | **UI:** Loading encerrado após timeout.<br>**Visual:** Exibição de Erro: "Não foi possível conectar ao servidor. Verifique sua conexão.". |
| CT-FE-LOGIN-006 | Alta | Validar comportamento de Token Expirado (Global). | 1. Estando logado, alterar validade do JWT para o passado.<br>2. Fazer qualquer requisição para a API. | **UI:** Interceptor pega o 401/403.<br>**Visual:** Logoff forçado. Limpeza de sessão no navegador. Redirecionamento instantâneo para `/login`. |

### 6.2. Módulo: Dashboard (Fila de Pedidos - Kanban)
*Pré-condição específica:* Usuário autenticado com token válido. Acesso à rota `/dashboard`.

| ID | Prioridade | Objetivo | Entradas / Passos | Resultado Esperado |
|---|---|---|---|---|
| CT-FE-DASH-001 | Alta | Validar carregamento inicial com sucesso. | 1. Acessar `/dashboard`. | **UI:** Exibição de Skeletons durante o GET `/pedidos`.<br>**Visual:** Após 200 OK, skeletons somem e cards são renderizados nas respectivas colunas. |
| CT-FE-DASH-002 | Média | Validar estado vazio (Empty State). | 1. Acessar `/dashboard` sem pedidos pendentes na base. | **UI:** Requisição concluída sem erros.<br>**Visual:** Exibição central de mensagem amigável de lista vazia. |
| CT-FE-DASH-003 | Alta | Validar erro ao carregar pedidos. | 1. Simular erro 500 no GET `/pedidos`. | **UI:** Skeletons somem.<br>**Visual:** Erro exibido com a **mensagem EXATA da API** (ou fallback genérico) e botão de "Tentar Novamente". |
| CT-FE-DASH-004 | Alta | Validar transição de status com sucesso (Optimistic UI). | 1. Arrastar Pedido #123 de "Recebido" para "Em Preparo". | **UI:** Card indica loading imediatamente na nova coluna.<br>**Visual:** Após 200 OK, card se consolida. Toast exibe **mensagem de sucesso EXATA da API**. |
| CT-FE-DASH-005 | Alta | Validar falha na transição de status (Rollback visual). | 1. Arrastar Pedido #123 para "Em Preparo".<br>2. Simular retorno de erro (ex: 400). | **UI:** Card reverte sua animação automaticamente ("Rollback visual").<br>**Visual:** Toast exibe a **mensagem de erro EXATA retornada pela API**. |
| CT-FE-DASH-006 | Média | Validar bloqueio de transição inválida no front. | 1. Arrastar pedido de "Recebido" direto para "Pronto". | **UI:** Dropzone "Pronto" bloqueada.<br>**Visual:** Card retorna imediatamente à coluna "Recebido", sem requisição à API. |
| CT-FE-DASH-007 | Baixa | Validar sincronização de atualizações simultâneas. | 1. Front (Aba A) move Pedido #100.<br>2. Front (Aba B) cancela o mesmo pedido. | **Visual:** Pedido #100 atualizado/removido da Aba A silenciosamente sem crash de layout. |

### 6.3. Módulo: Novo Pedido
*Pré-condição específica:* Acesso à tela de Novo Pedido (`/novo-pedido`).

| ID | Prioridade | Objetivo | Entradas / Passos | Resultado Esperado |
|---|---|---|---|---|
| CT-FE-PED-001 | Alta | Validar bloqueio de submissão sem itens. | 1. Preencher cliente.<br>2. Confirmar Pedido sem itens. | **UI:** Botão não dispara requisição.<br>**Visual:** Botão `disabled` OU tooltip vermelho informando bloqueio. |
| CT-FE-PED-002 | Média | Validar cálculo dinâmico do carrinho. | 1. Adicionar 2 Pizzas e 1 Refri.<br>2. Subtrair 1 Pizza. | **UI:** Atualização em tempo real do Total.<br>**Visual:** Total final correto renderizado instantaneamente. |
| CT-FE-PED-003 | Alta | Validar criação de pedido com sucesso. | 1. Preencher cliente e adicionar item.<br>2. Confirmar Pedido. | **UI:** Botão em loading e `disabled`.<br>**Visual:** API retorna 201. Modal exibindo **mensagem EXATA de sucesso da API**. |
| CT-FE-PED-004 | Alta | Validar erro retornado pela API na criação. | 1. Preencher pedido.<br>2. Simular erro 400 da API. | **UI:** Botão sai de loading e fica habilitado.<br>**Visual:** O Modal não abre. Exibição da **mensagem EXATA retornada pela API**. O carrinho local é preservado. |

### 6.4. Módulo: Histórico
*Pré-condição específica:* Acesso à tela `/historico`.

| ID | Prioridade | Objetivo | Entradas / Passos | Resultado Esperado |
|---|---|---|---|---|
| CT-FE-HIST-001 | Média | Validar estado vazio no Histórico. | 1. Acessar com banco recém-iniciado. | **UI:** GET retorna array vazio.<br>**Visual:** Empty State ilustrado com texto auxiliar. |
| CT-FE-HIST-002 | Baixa | Validar erro de carregamento. | 1. Simular Timeout / 500 no GET. | **UI:** Skeletons somem.<br>**Visual:** Exibição da **mensagem EXATA da API** com botão de recarregar. |
| CT-FE-HIST-003 | Média | Validar carregamento e ordenação corretos. | 1. Acessar com múltiplos pedidos. | **UI:** Dados mapeados.<br>**Visual:** Apenas status terminais. Ordenação decrescente de data confirmada. |
| CT-FE-HIST-004 | Baixa | Validar paginação / Scroll Infinito. | 1. Rolar a página até o limite atual. | **UI:** Aparecimento de spinner de loading no rodapé.<br>**Visual:** Novos itens são anexados sem piscar a tela ou perder posição de scroll. |
