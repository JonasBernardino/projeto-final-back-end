# Projeto Final da Disciplina  
## Back-End Avançado com Spring Boot

## 1. Objetivo do Projeto

Desenvolver uma aplicação back-end utilizando **Java** e **Spring Boot**, aplicando os conceitos estudados ao longo da disciplina, com foco em:

- arquitetura em camadas;
- boas práticas de desenvolvimento;
- persistência de dados;
- documentação da API;
- qualidade de código;
- organização e clareza da solução.

O projeto deverá representar uma solução para um problema de negócio real ou simulado, por meio da construção de uma **API REST** funcional, organizada e escalável.

---

## 2. Formação das Equipes

- O projeto poderá ser desenvolvido em equipes de até **3 alunos**.
- Todos os integrantes devem participar efetivamente do desenvolvimento.
- Todos os integrantes devem estar aptos a apresentar a solução e explicar as principais decisões técnicas adotadas no projeto.

---

## 3. Tema do Projeto

O tema do projeto será **livre**, desde que aprovado pelo professor.

### Exemplos de temas
- sistema de reservas;
- sistema de biblioteca;
- controle de estoque;
- agendamento de consultas;
- gerenciamento de eventos;
- plataforma de cursos;
- gerenciamento de chamados;
- sistema de pedidos.

O domínio escolhido deve permitir a implementação de **regras de negócio reais**, e não apenas operações básicas de cadastro.

---

## 4. Requisitos Mínimos Obrigatórios

O projeto deve conter, no mínimo, os seguintes requisitos:

### 4.1 API REST
- Implementação de uma API REST com endpoints coerentes com o domínio escolhido;
- Uso correto dos métodos HTTP (`GET`, `POST`, `PUT` ou `PATCH`, `DELETE`);
- Retorno de respostas com códigos HTTP adequados.

### 4.2 Arquitetura
- Organização em camadas, no mínimo:
  - `controller`
  - `service`
  - `repository`
- Separação clara de responsabilidades;
- Código organizado, legível e coeso.

### 4.3 Persistência de Dados
- Integração com banco de dados relacional;
- Uso de **Spring Data JPA**;
- Mapeamento de entidades com relacionamentos, quando necessário;
- Base de dados consistente com o domínio proposto.

### 4.4 Regras de Negócio
- O sistema deve conter **regras de negócio reais**, e não apenas um CRUD simples;
- Deve haver validações e comportamentos específicos do domínio.

#### Exemplos de regras de negócio
- impedir reserva em horário já ocupado;
- não permitir exclusão de recurso vinculado;
- calcular status automaticamente;
- validar limite de quantidade ou capacidade;
- controlar fluxo de status.

### 4.5 Tratamento de Exceções
- Implementação de tratamento global de erros;
- Retorno padronizado para mensagens de erro;
- Uso adequado de exceções de negócio.

### 4.6 Validação de Dados
- Validação de entrada com **Bean Validation** (`@NotBlank`, `@NotNull`, `@Email`, entre outras);
- Rejeição de dados inválidos com mensagens claras.

### 4.7 DTOs
- Utilização de DTOs para entrada e saída de dados;
- Não expor diretamente as entidades nas APIs.

### 4.8 Documentação da API
- Documentação com **Swagger/OpenAPI**;
- Endpoints descritos de forma clara e testável.

### 4.9 Controle de Versão
- Uso obrigatório de **Git**;
- Repositório organizado;
- Histórico de commits coerente com a evolução do projeto;
- Utilização de **Git Flow** como estratégia de organização das branches.

---

## 5. Requisitos Técnicos Obrigatórios

O projeto deve utilizar obrigatoriamente:

- Java
- Spring Boot
- Spring Web
- Spring Data JPA
- Banco de dados relacional
- Maven ou Gradle
- Swagger/OpenAPI
- Git/GitHub

---

## 6. Entregáveis

Cada equipe deverá entregar os seguintes itens:

### 6.1 Código-fonte
- Link do repositório do projeto no **GitHub**.

### 6.2 README do Projeto
O repositório deverá conter um arquivo `README.md` com, no mínimo:

- nome do projeto;
- descrição da solução;
- objetivo do sistema;
- tecnologias utilizadas;
- instruções para execução;
- descrição resumida da arquitetura;
- integrantes da equipe;
- link da documentação da API, quando aplicável.

### 6.3 Apresentação Final
A equipe deverá apresentar:

- o problema que está sendo resolvido;
- a modelagem da solução;
- a arquitetura implementada;
- os principais endpoints;
- as regras de negócio desenvolvidas;
- a execução do sistema.

---

## 7. Observações Importantes

- Projetos que se limitem a um CRUD simples, sem regras de negócio relevantes, **não atenderão adequadamente ao objetivo da disciplina**.
- A qualidade técnica da solução será mais importante do que a quantidade de funcionalidades.
- O projeto deve demonstrar domínio dos conceitos de desenvolvimento back-end com Spring Boot, organização arquitetural e boas práticas de implementação.

---
