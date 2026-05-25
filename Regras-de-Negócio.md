# Regras de Negócio — PizzaFlow WEB

---

## 1. Fluxo de Pedidos

- **RN-01:** O fluxo do pedido é **sequencial e unidirecional**:
  
  `Recebido → Preparando → Pronto → Entregue`

- **RN-02:** Não é permitido pular etapas no fluxo.

- **RN-03:** Não é permitido retroceder o status do pedido.

---

## 2. Criação de Pedidos

- **RN-04:** Um pedido **não pode ser criado sem itens**.

- **RN-05:** Todo pedido deve possuir:
  - Cliente identificado
  - Pelo menos um item válido

- **RN-06:** O cálculo do valor total é responsabilidade exclusiva do **backend**.

---

## 3. Atualização de Status

- **RN-07:** Apenas usuários autorizados podem alterar o status do pedido.

- **RN-08:** A mudança de status deve respeitar a ordem do fluxo definido.

- **RN-09:** Toda atualização de status deve refletir imediatamente no sistema (sincronização com a API).

---

## 4. Cancelamento de Pedidos

- **RN-10:** O cancelamento é permitido apenas em pedidos em estágio inicial:
  - Status: `Recebido`

- **RN-11:** Pedidos cancelados:
  - Não devem seguir no fluxo do Kanban ativo

---

## 5. Histórico de Pedidos

- **RN-12:** O histórico deve exibir apenas pedidos com status final:
  - `Entregue` e `Cancelado`

- **RN-13:** Os pedidos devem ser exibidos em **ordem decrescente de data** (mais recentes primeiro).

- **RN-14:** O histórico não deve permitir edição ou alteração de pedidos.

---

## 6. Autenticação e Segurança

- **RN-15:** O acesso ao sistema deve ser feito via autenticação com **JWT**.

- **RN-16:** Usuários não autenticados não podem acessar áreas protegidas.

- **RN-17:** Tokens expirados devem invalidar a sessão automaticamente.

---

## 7. Comunicação com a API

- **RN-18:** O frontend deve utilizar a API como **fonte única da verdade**.

- **RN-19:** Todas as mensagens exibidas ao usuário devem ser:
  - Iguais às retornadas pela API (quando aplicável)

- **RN-20:** O sistema deve tratar corretamente:
  - Sucesso (200)
  - Erro de validação (400/401)
  - Erros internos (500)
  - Falha de conexão

---

## 8. Comportamento da Interface

- **RN-21:** A interface deve apresentar feedback visual durante requisições:
  - Loading
  - Erro
  - Sucesso

- **RN-22:** Botões de ação devem ser desativados durante requisições para evitar duplicidade.

- **RN-23:** A interface não deve travar ou entrar em estado inconsistente em caso de erro.

---