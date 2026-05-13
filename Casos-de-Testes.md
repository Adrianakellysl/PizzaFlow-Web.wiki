# Especificação de Testes - PizzaFlow WEB (ISO/IEC 29119-3)

---

## 1. Introdução e Escopo

Este documento descreve a especificação de testes do front-end do sistema **PizzaFlow WEB**, com foco na interface (React) e integração com API REST.

### Módulos cobertos:
- Login
- Dashboard (Kanban)
- Novo Pedido
- Histórico

### Objetivo:
Garantir:
- Qualidade da interface
- Rastreabilidade
- Cobertura dos comportamentos esperados

---

## 2. Pré-condições e Pós-condições Globais

### Pré-condições Globais (PCG)

- **PCG-01:** Front-end (React + Vite) em execução, sem erros de build
- **PCG-02:** API REST disponível e compatível (exceto testes de indisponibilidade)
- **PCG-03:** Base de dados populada com massa de QA

---

### Pós-condições Globais (PTG)

- **PTG-01:** Estado visual deve refletir fielmente o backend
- **PTG-02:** Nenhuma ação deve causar:
  - travamento silencioso
  - loop infinito

---

## 3. Critérios de Aprovação (Definition of Done - DoD)

Para aprovação:

- **DoD-01 (Integração):**
  - Front-end trata corretamente respostas:
    - 200 (sucesso)
    - 400 / 401 / 500 (erro)

- **DoD-02 (Fidelidade de Mensagem):**
  - Mensagens devem ser **EXATAMENTE** as da API
  - Proibido hardcode (exceto erro de rede)

- **DoD-03 (Feedback Visual):**
  - Loading obrigatório (>300ms):
    - spinner
    - skeleton
    - indicadores visuais

- **DoD-04 (Proteção de Duplo Clique):**
  - Botões ficam `disabled` após clique

---

## 4. Massa de Dados de Teste

### 4.1 Usuários

| ID | Tipo | Email | Senha | Uso |
|---|---|---|---|---|
| USR-001 | Admin | admin@pizzaria.com | 123456 | Login válido |
| USR-002 | Bloqueado| bloqueado@pizzaflow.com | Senha123! | Teste 401 |

---

### 4.2 Produtos

| ID | Nome | Preço | Status |
|---|---|---|---|
| PROD-001 | Pizza Calabresa | R$ 40,00 | Disponível |
| PROD-002 | Refrigerante Cola 2L | R$ 10,00 | Disponível |
| PROD-003 | Pizza Marguerita | R$ 45,00 | Esgotado |

---

## 5. Matriz de Rastreabilidade

| Regra | Casos de Teste |
|---|---|
| RN-01: Autenticação JWT | CT-FE-LOGIN-001, 003, 006 |
| RN-02: Dashboard em tempo real | CT-FE-DASH-001, 004, 007 |
| RN-03: Transições válidas | CT-FE-DASH-004, 005, 006 |
| RN-04: Pedido sem itens bloqueado | CT-FE-PED-001 |
| RN-05: Fidelidade de mensagem | CT-FE-LOGIN-003, DASH-005, PED-004 |

---

## 6. Casos de Teste

---

### 6.1 Login

**Pré-condição:** Usuário não autenticado (`/login`)

| ID | Prioridade | Objetivo | Passos | Resultado |
|---|---|---|---|---|
| CT-FE-LOGIN-001 | Alta | Login válido | Inserir credenciais válidas → Entrar | Loading + disabled → 200 → salvar JWT → redirect `/dashboard` |
| CT-FE-LOGIN-002 | Média | Campos vazios | Clicar sem preencher | Sem request → erro visual |
| CT-FE-LOGIN-003 | Alta | Credenciais inválidas | Senha incorreta | Mensagem **exata da API** + limpar senha |
| CT-FE-LOGIN-004 | Baixa | Requisição inválida | Enviar sem email | Mensagem **exata da API** |
| CT-FE-LOGIN-005 | Alta | API offline | Derrubar API | Mensagem de erro de conexão |
| CT-FE-LOGIN-006 | Alta | Token expirado | Forçar expiração | Logout + redirect `/login` |

---

### 6.2 Dashboard (Kanban)

**Pré-condição:** Usuário autenticado (`/dashboard`)

| ID | Prioridade | Objetivo | Passos | Resultado |
|---|---|---|---|---|
| CT-FE-DASH-001 | Alta | Carregamento inicial | Acessar dashboard | Skeleton → render após 200 |
| CT-FE-DASH-002 | Média | Lista vazia | Sem pedidos | Empty state |
| CT-FE-DASH-003 | Alta | Erro de carregamento | Simular 500 | Mensagem da API + retry |
| CT-FE-DASH-004 | Alta | Transição sucesso | Arrastar card | Optimistic UI + sucesso |
| CT-FE-DASH-005 | Alta | Falha na transição | Simular erro | Rollback + mensagem API |
| CT-FE-DASH-006 | Média | Transição inválida | Recebido → Pronto | Bloqueio sem request |
| CT-FE-DASH-007 | Baixa | Sincronização | Ações simultâneas | Atualização sem crash |

---

### 6.3 Novo Pedido

**Pré-condição:** `/novo-pedido`

| ID | Prioridade | Objetivo | Passos | Resultado |
|---|---|---|---|---|
| CT-FE-PED-001 | Alta | Bloquear sem itens | Confirmar vazio | Botão bloqueado |
| CT-FE-PED-002 | Média | Cálculo carrinho | Alterar itens | Total atualizado |
| CT-FE-PED-003 | Alta | Sucesso | Criar pedido | 201 + mensagem API |
| CT-FE-PED-004 | Alta | Erro API | Simular 400 | Mensagem API + manter carrinho |

---

### 6.4 Histórico

**Pré-condição:** `/historico`

| ID | Prioridade | Objetivo | Passos | Resultado |
|---|---|---|---|---|
| CT-FE-HIST-001 | Média | Lista vazia | Base limpa | Empty state |
| CT-FE-HIST-002 | Baixa | Erro | Simular 500 | Mensagem API + reload |
| CT-FE-HIST-003 | Média | Ordenação | Vários pedidos | Ordem decrescente |
| CT-FE-HIST-004 | Baixa | Scroll infinito | Rolar página | Loading + append sem glitch |

---