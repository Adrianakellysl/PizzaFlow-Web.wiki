# Documento de Visão do Projeto

## 1. Objetivo

Este projeto tem como objetivo desenvolver uma aplicação completa (Front-end e Back-end) para gerenciamento de pedidos, com foco em
qualidade de software (QA), validação de regras de negócio e testes automatizados.

## 2. Descrição Geral

A aplicação permite autenticação de usuários, visualização de pedidos em tempo real e gerenciamento de status dos pedidos.

## 3. Problema Resolvido

Garantir que pedidos sejam processados corretamente, respeitando regras de negócio e mantendo consistência entre backend e frontend.

## 4. Público-Alvo

-   Usuários operadores de pedidos
-   Equipes de QA
-   Desenvolvedores

## 5. Funcionalidades Principais

-   Login com autenticação JWT
-   Dashboard com pedidos em tempo real
-   Criação de pedidos
-   Atualização de status (Recebido → Preparando → Pronto)

## 6. Regras de Negócio

-   Autenticação obrigatória
-   Pedido não pode ser criado sem itens
-   Fluxo de status deve seguir ordem definida
-   Mensagens da API devem ser refletidas no frontend

## 7. Tecnologias Utilizadas

### Backend

-   Node.js
-   Express
-   Mocha
-   Chai
-   Supertest

### Frontend

-   React
-   Vitest
-   React Testing Library

## 8. Tipos de Testes

-   Testes End-to-End (Backend)
-   Testes de Componente (Frontend)

## 9. Diferenciais do Projeto

-   Foco em QA
-   Cobertura de regras de negócio
-   Integração entre testes e requisitos

## 10. Possíveis Melhorias Futuras

-   Testes E2E no frontend
-   Integração contínua (CI/CD)
-   Banco de dados persistente
