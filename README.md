# 🛒 Desafio Fullstack E-commerce

## 🎯 Objetivo
**Desenvolver uma aplicação fullstack de e-commerce, composta por:**

Uma API REST em Java seguindo uma arquitetura mínima MVC
Uma interface web (frontend) baseada em um layout do Figma, utilizando React, Tailwind CSS e JavaScript/TypeScript, voltada para desktop.

O objetivo do desafio é avaliar habilidades de arquitetura, organização de código, lógica de negócio, integração frontend/backend e boas práticas de desenvolvimento.

---
## 📌 Escopo Funcional
O sistema deve permitir que um usuário realize um fluxo básico de compra, conforme o diagrama abaixo:
### 🔄 Fluxo do Usuário
```
- Acessar a aplicação
- Realizar Login
- Caso não possua conta, Criar Conta
- Visualizar Lista de Produtos
- Adicionar produtos ao carrinho
- Revisar carrinho
- Checkout
- Criar pedido
```
**O fluxo deve respeitar essa jornada mínima, podendo ser estendido com funcionalidades extras.**
---

## 🧱 Backend – API Java (E-commerce)
### 🏗️ Arquitetura Obrigatória
A API deve seguir obrigatoriamente uma estrutura mínima baseada em MVC, conforme abaixo:
```
src/main/java
└── com.seuprojeto.ecommerce
    ├── controller
    ├── service
    ├── repository
    ├── domain/model
    ├── dto
    └── config (opcional)
```
### 📐 Camadas
* Controller

    * Exposição dos endpoints REST 
    * Não deve conter regra de negócio

* Service

    * Regras de negócio
    * Orquestração de processos (ex: criar pedido, validar carrinho)

* Repository

    * Persistência de dados
    * Uso de JPA ou abordagem semelhante

* Domain / Model

    * Entidades do domínio (User, Product, Cart, Order, etc.)

* DTOs

    * Objetos de entrada (request) e saída (response)
    * Evitar exposição direta das entidades

## ⚙️ Requisitos Técnicos

* Java (preferencialmente com Spring Boot)
* API REST
* Persistência pode ser:

    * Banco em memória (H2) ou
    * Banco de dados relacionais postgres/mysql/mariadb

* Separação clara de responsabilidades
* Código limpo e organizado

## ✅ Itens Opcionais (Diferenciais)

* Validação com javax.validation (@NotNull, @Email, etc.)
* Tratamento global de erros com @ControllerAdvice
* Paginação e ordenação
* Swagger/OpenAPI
* Mapeamento com MapStruct
* Testes unitários

---
## 🎨 Frontend – Aplicação Web
### 🖥️ Plataforma

* Web Desktop

🛠️ Tecnologias Obrigatórias

React
JavaScript ou TypeScript
Tailwind CSS
Consumo da API via HTTP (fetch ou axios)

### 🎨 Layout

* O layout deve ser fiel ao Figma disponibilizado
* Link do Figma:
    * https://www.figma.com/design/kqDqsKZ8aFPjbCtPg7E40P/Front-para-API
!> [!IMPORTANT]
> Pequenas adaptações são permitidas, desde que a experiência principal seja mantida.

---
## 📐 Organização Sugerida
```
src/
├── pages
├── components
├── services (API)
├── hooks
├── contexts (opcional)
└── styles
```
---
## ✅ Requisitos Funcionais do Front

* Tela de login
* Tela de criação de conta
* Listagem de produtos
* Carrinho de compras
* Checkout
* Integração completa com a API
---
## 📋 Organização e Planejamento (Opcional)
Como diferencial, o candidato pode:

* Criar histórias de usuário
* Listar tarefas em formato de checklist
* Vincular tasks às histórias
* Utilizar qualquer ferramenta de organização (GitHub Projects, Issues, etc.)
---
## 🧪 Entrega
### 📦 Repositórios

* 1 repositório para o backend
* 1 repositório para o frontend

Cada repositório deve conter:

* README com instruções de execução
* Documentação básica das decisões técnicas

### 📑 O README deve conter

* Como rodar o projeto
* Tecnologias utilizadas
* Estrutura do projeto
* Possíveis melhorias
---
## 🏆 Critérios de Avaliação

* Organização e arquitetura
* Fidelidade ao desafio proposto
* Qualidade do código
* Clareza e legibilidade
* Separação de responsabilidades
* Integração frontend/backend
* Tratamento de erros
* Diferenciais implementados


## 🚀 Diferenciais Extras

* Autenticação com JWT
* Controle de estoque
* Boas práticas de UX
* Testes automatizados
* Docker (opcional)
