# Documento de Visão do Projeto  
**Projeto:** PizzaFlow WEB  

---

## 1. Visão Geral

O **PizzaFlow** é um sistema web de gerenciamento operacional para pizzarias de pequeno e médio porte.  
A solução substitui comandas de papel por um quadro Kanban digital em tempo real, trazendo mais organização, rastreabilidade e eficiência ao fluxo de pedidos.

**Objetivo principal:**  
Reduzir erros operacionais, melhorar a comunicação entre atendimento e cozinha, e diminuir o tempo de entrega.

---

## 2. Problema

Pizzarias enfrentam problemas recorrentes, principalmente em horários de pico:

- Perda ou extravio de pedidos (comandas físicas)
- Falta de visibilidade do status dos pedidos
- Dificuldade em priorização e organização da produção
- Respostas lentas ao cliente sobre andamento do pedido

---

## 3. Solução Proposta

Desenvolver uma aplicação web baseada em **Kanban**, conectando:

- Atendimento (entrada do pedido)
- Cozinha (preparo)
- Expedição (finalização)

### O sistema deve garantir:
- Interface simples e intuitiva (baixo tempo de treinamento)
- Atualização em tempo real dos pedidos
- Integridade e segurança dos dados via API REST

---

## 4. Personas (Usuários do Sistema)

| Perfil | Descrição | Ações |
|------|--------|------|
| **Atendente** | Responsável por registrar pedidos | Criar pedidos e acompanhar status |
| **Cozinha (Pizzaiolo)** | Responsável pelo preparo | Atualizar status dos pedidos |
| **Gerente** | Supervisão geral | Consultar histórico e analisar operação |

---

## 5. Funcionalidades Principais

- **Autenticação (JWT):** Controle de acesso seguro  
- **Dashboard Kanban:** Visualização dos pedidos por status  
- **Novo Pedido:** Criação rápida com cálculo automático  
- **Histórico:** Consulta de pedidos finalizados ou cancelados  

---

## 6. Regras de Negócio

- **RN-01:** O fluxo do pedido é unidirecional  
  (`Recebido → Preparando → Pronto → Entregue`)

- **RN-02:** Cancelamento permitido apenas em pedidos iniciais

- **RN-03:** O backend é responsável pelos valores (fonte única da verdade)

---

## 7. Critérios de Sucesso (KPIs)

- Redução de 20% no tempo médio de entrega  
- Menos de 1% de erros ou perda de pedidos  
- Sistema estável durante horários de pico  

---

## 8. Roadmap (Evoluções Futuras)

- Melhorar responsividade (mobile/tablet)  
- Adicionar filtros no histórico  
- Melhorar feedback visual (loading, erros, sucesso)  

---