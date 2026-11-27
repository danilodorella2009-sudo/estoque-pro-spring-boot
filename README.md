# 📦 EstoquePro

> Sistema web de gerenciamento e controle de estoque desenvolvido com **Java + Spring Boot + MySQL**.

O **EstoquePro** é uma aplicação web desenvolvida para facilitar o cadastro, acompanhamento e gerenciamento de produtos em estoque.

O projeto foi desenvolvido utilizando arquitetura baseada em **Spring Boot**, **Spring Data JPA**, **MySQL** e **Thymeleaf**, proporcionando uma aplicação organizada, funcional e com interface web responsiva.

---

## 🚀 Sobre o projeto

O sistema permite realizar as principais operações necessárias para o controle de um estoque, como:

- 📦 Cadastro de produtos
- 🔎 Busca de produtos
- 🏷️ Filtro por categoria
- ⚠️ Identificação de produtos com estoque baixo
- ➕ Entrada de unidades no estoque
- ➖ Saída de unidades do estoque
- ✏️ Edição de produtos
- 🗑️ Exclusão de produtos
- 📊 Visualização de indicadores do estoque
- 💰 Cálculo do valor total dos produtos em estoque
- 📱 Interface adaptada para diferentes tamanhos de tela

---

## 🖥️ Funcionalidades

### Dashboard

O sistema apresenta uma visão geral do estoque através de indicadores como:

- Total de produtos
- Quantidade total de unidades
- Valor total do estoque
- Produtos com estoque baixo
- Quantidade de categorias cadastradas

### Gerenciamento de produtos

Cada produto pode possuir informações como:

| Informação | Descrição |
|---|---|
| Nome | Nome do produto |
| Categoria | Categoria à qual o produto pertence |
| Preço | Valor unitário do produto |
| Quantidade | Quantidade disponível no estoque |

### Controle de estoque

O sistema permite aumentar ou diminuir a quantidade disponível de cada produto diretamente pela interface.

Produtos com quantidade inferior a **5 unidades** são identificados como estoque baixo.

---

## 🛠️ Tecnologias utilizadas

### Backend

- ☕ Java 17/21
- 🌱 Spring Boot
- 🌐 Spring Web
- 🗄️ Spring Data JPA
- 🐬 MySQL

### Frontend

- HTML5
- CSS3
- Thymeleaf

### Ferramentas

- Maven
- Git
- GitHub
- MySQL

---

## 📁 Estrutura do projeto

```text
estoque-pro-spring-boot/
│
├── src/
│   └── main/
│       ├── java/
│       │   └── br/
│       │       └── com/
│       │           └── senai/
│       │               └── estoque/
│       │                   ├── controller/
│       │                   │   └── ProdutoController.java
│       │                   │
│       │                   ├── model/
│       │                   │   └── Produto.java
│       │                   │
│       │                   ├── repository/
│       │                   │   └── ProdutoRepository.java
│       │                   │
│       │                   └── EstoqueApplication.java
│       │
│       └── resources/
│           ├── static/
│           │   └── css/
│           │       └── estilo.css
│           │
│           ├── templates/
│           │   ├── index.html
│           │   └── editar.html
│           │
│           ├── application.properties
│           └── schema.sql
│
├── pom.xml
└── README.md
```

---

## 🗄️ Banco de dados

O projeto utiliza **MySQL**.

Antes de executar a aplicação, crie o banco de dados:

```sql
CREATE DATABASE IF NOT EXISTS estoque_senai;

USE estoque_senai;
```

A criação e atualização da tabela de produtos são gerenciadas pelo **JPA/Hibernate**.

---

## ⚙️ Configuração

No arquivo:

```text
src/main/resources/application.properties
```

configure as informações de acesso ao MySQL:

```properties
server.port=8080

spring.datasource.url=jdbc:mysql://localhost:3306/estoque_senai?useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=UTC
spring.datasource.username=root
spring.datasource.password=sua_senha_aqui

spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQLDialect
```

> ⚠️ Substitua `sua_senha_aqui` pela senha configurada no seu MySQL.

---

## ▶️ Como executar

### 1. Clone o repositório

```bash
git clone https://github.com/SEU-USUARIO/estoque-pro-spring-boot.git
```

### 2. Entre na pasta

```bash
cd estoque-pro-spring-boot
```

### 3. Configure o banco de dados

Crie o banco:

```sql
CREATE DATABASE estoque_senai;
```

Depois configure o usuário e a senha no arquivo `application.properties`.

### 4. Execute a aplicação

Utilizando Maven:

```bash
mvn spring-boot:run
```

Ou execute a classe:

```text
EstoqueApplication.java
```

### 5. Acesse o sistema

Abra no navegador:

```text
http://localhost:8080
```

---

## 🔄 Fluxo da aplicação

```text
              ┌─────────────────┐
              │     Usuário     │
              └────────┬────────┘
                       │
                       ▼
              ┌─────────────────┐
              │   Interface     │
              │    Thymeleaf    │
              └────────┬────────┘
                       │
                       ▼
              ┌─────────────────┐
              │   Controller    │
              │ Spring Boot     │
              └────────┬────────┘
                       │
                       ▼
              ┌─────────────────┐
              │ Spring Data JPA │
              └────────┬────────┘
                       │
                       ▼
              ┌─────────────────┐
              │      MySQL      │
              └─────────────────┘
```

---

## 🎯 Objetivos do projeto

O projeto tem como principais objetivos:

- Aplicar conceitos de programação orientada a objetos;
- Desenvolver uma aplicação web utilizando Java;
- Utilizar o framework Spring Boot;
- Trabalhar com persistência de dados;
- Integrar uma aplicação Java com MySQL;
- Utilizar operações CRUD;
- Desenvolver uma interface web funcional;
- Praticar organização e estruturação de projetos.

---

## 📚 Conceitos aplicados

Durante o desenvolvimento foram utilizados conceitos como:

- Programação Orientada a Objetos
- Classes e objetos
- Encapsulamento
- MVC
- CRUD
- APIs e rotas HTTP
- Persistência de dados
- ORM com JPA/Hibernate
- Banco de dados relacional
- Integração Backend + Frontend
- Templates com Thymeleaf
- Desenvolvimento web responsivo

---

## 📌 Status do projeto

🟢 **Em desenvolvimento**

O projeto possui as principais funcionalidades de gerenciamento de estoque implementadas e pode receber novas funcionalidades e melhorias futuramente.

---

## 🔮 Possíveis melhorias

Algumas funcionalidades que podem ser adicionadas futuramente:

- 🔐 Sistema de login e autenticação
- 👥 Controle de usuários
- 📈 Gráficos e relatórios
- 📋 Histórico de movimentações
- 📄 Exportação de relatórios
- 🔔 Sistema de notificações
- 📊 Relatórios de entrada e saída
- 📑 Paginação de produtos
- 🏷️ Gerenciamento avançado de categorias

---

## 👨‍💻 Autor

**Danilo José Dorella Neto**

Projeto desenvolvido para fins acadêmicos e de aprendizado em desenvolvimento de sistemas.

---

## 📄 Licença

Este projeto foi desenvolvido para fins educacionais e acadêmicos.
