# Documentação de Testes - PizzaFlow WEB

Este documento segue as diretrizes da norma **ISO/IEC 29119-3** para documentação de testes de software, descrevendo a estratégia, os ambientes, os cenários, os casos de teste e os critérios de aceitação para a garantia da qualidade (QA) do frontend do sistema PizzaFlow.

---

# 1. Estratégia e Ambiente de Testes

## 1.1 Estratégia de Testes

A estratégia adotada separa as responsabilidades entre testes rápidos e isolados e testes completos de fluxo de usuário:

- **Testes Unitários (Vitest):**
  Validação isolada de funções, regras de negócio e comportamentos específicos da interface.

- **Testes de Integração (Vitest + React Testing Library):**
  Validação da comunicação entre componentes React, estados da interface e integração com serviços simulados da API.

- **Testes End-to-End - E2E (Cypress):**
  Validação dos fluxos completos da aplicação em navegador real, simulando o comportamento do usuário.

Nos testes unitários e integrados, o client da API (`src/api/client.js`) é totalmente mockado utilizando `vi.mock()`.

Nos testes E2E, as chamadas HTTP são interceptadas através do `cy.intercept()`, garantindo isolamento dos testes e evitando alterações em banco de dados real.

---

## 1.2 Ambiente de Testes

| Item | Tecnologia |
| :--- | :--- |
| Runtime | Node.js v18+ |
| Gerenciador | NPM |
| Unitários | Vitest |
| Integração | React Testing Library |
| E2E | Cypress |
| Frontend | React + Vite |

### Massa de Dados Padrão (E2E)

| Campo | Valor |
| :--- | :--- |
| Email | `admin@pizzaria.com` |
| Senha | `123456` |

---

# 2. Definição de Pronto (Definition of Done - DoD)

Para que uma funcionalidade seja considerada pronta no PizzaFlow, ela deve atender aos seguintes critérios:

1. Código implementado de acordo com as regras de negócio.
2. Interface responsiva e aderente ao padrão visual do projeto.
3. Tratamento adequado dos estados:
   - Loading
   - Sucesso
   - Erro
   - Estado vazio
4. Testes unitários implementados e aprovados.
5. Testes de integração implementados e aprovados.
6. Testes E2E implementados e aprovados.
7. Ausência de erros e warnings no console do navegador.
8. Fluxos críticos cobertos por cenários negativos.

---

# 3. Matriz de Rastreabilidade

| Funcionalidade | Regra de Negócio | Testes Unitários/Integração | Testes E2E |
| :--- | :--- | :--- | :--- |
| Login | Campos obrigatórios; Tratamento de autenticação | CT-FE-LOGIN-001 a 004 | CT-FE-LOGIN-E2E-001 a 003 |
| Novo Pedido | Cliente obrigatório; Quantidade válida | CT-FE-PED-001 a 004 | CT-FE-PED-E2E-001 a 003 |
| Dashboard | Avanço de status; Controle de edição | CT-FE-DASH-001 a 004 | CT-FE-DASH-E2E-001 a 004 |
| Histórico | Exibir apenas pedidos finalizados | CT-FE-HIST-001 a 005 | CT-FE-HIST-E2E-001 e 002 |

---

# 4. Casos de Teste

# 4.1 Testes Unitários

## Autenticação (Login)

| ID | Descrição | Pré-condições | Passos | Resultado Esperado |
| :--- | :--- | :--- | :--- | :--- |
| CT-FE-LOGIN-001 | Deve bloquear login quando email e senha estiverem vazios | Nenhuma | 1. Limpar campos<br>2. Clicar em Entrar | Exibe mensagens de campo obrigatório e não envia requisição |
| CT-FE-LOGIN-002 | Deve exibir loading e desabilitar botão durante autenticação | API mockada com atraso | 1. Inserir credenciais válidas<br>2. Clicar em Entrar | Botão altera para "Entrando..." e permanece desabilitado |
| CT-FE-LOGIN-003 | Deve limpar senha após erro de autenticação | API retorna erro 401 | 1. Inserir senha inválida<br>2. Clicar em Entrar | Exibe mensagem de erro, limpa senha e mantém foco no campo |
| CT-FE-LOGIN-004 | Deve salvar token após login válido | API retorna token válido | 1. Inserir credenciais válidas<br>2. Clicar em Entrar | Token salvo corretamente e callback de autenticação executado |

---

## Novo Pedido

| ID | Descrição | Pré-condições | Passos | Resultado Esperado |
| :--- | :--- | :--- | :--- | :--- |
| CT-FE-PED-001 | Deve bloquear envio sem nome do cliente | Nenhuma | 1. Tentar enviar formulário vazio | Formulário impede envio |
| CT-FE-PED-002 | Deve recalcular total ao alterar quantidade | Cardápio carregado | 1. Alterar quantidade do item | Valor total atualizado corretamente |
| CT-FE-PED-003 | Deve exibir erro quando API falhar ao criar pedido | API mockada com erro 500 | 1. Preencher formulário<br>2. Enviar pedido | Exibe mensagem de erro sem perder dados preenchidos |
| CT-FE-PED-004 | Deve exibir modal de sucesso após criação do pedido | API mockada com sucesso | 1. Enviar pedido válido | Modal de sucesso renderizado |

---

# 4.2 Testes de Integração

## Dashboard (Kanban)

| ID | Descrição | Pré-condições | Passos | Resultado Esperado |
| :--- | :--- | :--- | :--- | :--- |
| CT-FE-DASH-001 | Deve renderizar pedidos após carregamento | API mockada com pedidos | 1. Abrir Dashboard | Loading exibido inicialmente e pedidos renderizados após carregamento |
| CT-FE-DASH-002 | Deve exibir estado vazio quando não houver pedidos | API retorna lista vazia | 1. Abrir Dashboard | Exibe mensagem "Sem pedidos aqui" |
| CT-FE-DASH-003 | Deve permitir nova tentativa após erro | API mockada com erro | 1. Abrir Dashboard com falha | Exibe mensagem de erro e botão de retry |
| CT-FE-DASH-004 | Deve atualizar status após sucesso da API | Mock de atualização habilitado | 1. Avançar pedido no Kanban | Pedido muda de coluna corretamente |

---

## Histórico

| ID | Descrição | Pré-condições | Passos | Resultado Esperado |
| :--- | :--- | :--- | :--- | :--- |
| CT-FE-HIST-001 | Deve exibir estado vazio sem pedidos finalizados | Lista vazia | 1. Abrir Histórico | Exibe mensagem de estado vazio |
| CT-FE-HIST-002 | Deve exibir erro e permitir nova tentativa | API mockada com falha | 1. Abrir Histórico | Exibe mensagem de erro e botão de retry |
| CT-FE-HIST-003 | Deve listar pedidos entregues e cancelados | Massa mockada com pedidos finalizados | 1. Abrir Histórico | Apenas pedidos finalizados são renderizados |
| CT-FE-HIST-004 | Deve carregar mais itens quando houver paginação | Histórico com múltiplos registros | 1. Clicar em "Carregar mais" | Novos itens aparecem na tela |
| CT-FE-HIST-005 | Deve ocultar pedidos ativos | Massa contendo pedidos ativos | 1. Abrir Histórico | Pedidos ativos não aparecem |

---

# 4.3 Testes End-to-End (Cypress)

## Autenticação (Login)

| ID | Descrição | Pré-condições | Passos | Resultado Esperado |
| :--- | :--- | :--- | :--- | :--- |
| CT-FE-LOGIN-E2E-001 | Deve permitir login válido | API interceptada com status 200 | 1. Inserir credenciais válidas<br>2. Entrar | Usuário acessa Dashboard |
| CT-FE-LOGIN-E2E-002 | Deve exibir erro com credenciais inválidas | API interceptada com status 401 | 1. Inserir senha incorreta<br>2. Entrar | Mensagem de erro exibida |
| CT-FE-LOGIN-E2E-003 | Deve bloquear envio com campos vazios | Nenhuma | 1. Tentar enviar formulário vazio | Formulário inválido impede envio |

---

## Novo Pedido

| ID | Descrição | Pré-condições | Passos | Resultado Esperado |
| :--- | :--- | :--- | :--- | :--- |
| CT-FE-PED-E2E-001 | Deve bloquear envio sem cliente | Usuário autenticado | 1. Enviar formulário vazio | Campo obrigatório destacado |
| CT-FE-PED-E2E-002 | Deve recalcular total estimado | Formulário carregado | 1. Alterar quantidade | Total atualizado corretamente |
| CT-FE-PED-E2E-003 | Deve criar pedido com sucesso | API interceptada com status 201 | 1. Preencher formulário válido<br>2. Enviar | Modal de sucesso exibido |

---

## Dashboard (Kanban)

| ID | Descrição | Pré-condições | Passos | Resultado Esperado |
| :--- | :--- | :--- | :--- | :--- |
| CT-FE-DASH-E2E-001 | Deve exibir pedidos nas colunas corretas | API retorna pedidos variados | 1. Abrir Dashboard | Pedidos organizados corretamente por status |
| CT-FE-DASH-E2E-002 | Deve avançar status do pedido | APIs PATCH e GET interceptadas | 1. Avançar pedido | Pedido muda de coluna |
| CT-FE-DASH-E2E-003 | Deve permitir edição de pedido recebido | API PUT interceptada | 1. Editar pedido recebido | Alteração salva com sucesso |
| CT-FE-DASH-E2E-004 | Deve cancelar pedido recebido | API DELETE interceptada | 1. Cancelar pedido | Pedido removido do Kanban |

---

## Histórico

| ID | Descrição | Pré-condições | Passos | Resultado Esperado |
| :--- | :--- | :--- | :--- | :--- |
| CT-FE-HIST-E2E-001 | Deve exibir estado vazio quando não houver histórico | API retorna lista vazia | 1. Abrir Histórico | Mensagem de estado vazio exibida |
| CT-FE-HIST-E2E-002 | Deve listar apenas pedidos finalizados | API retorna pedidos variados | 1. Abrir Histórico | Apenas pedidos entregues ou cancelados aparecem |

---

# 5. Testes Não Funcionais

| Categoria | Objetivo |
| :--- | :--- |
| Responsividade | Validar adaptação em diferentes tamanhos de tela |
| UX/UI | Garantir feedback visual adequado durante ações |
| Tratamento de Erros | Validar mensagens amigáveis ao usuário |
| Performance Inicial | Garantir renderização inicial sem travamentos |
| Console Browser | Garantir ausência de erros e warnings |

```