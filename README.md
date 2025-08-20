

# 📚 Fórum Hub - Desafio Spring

Este projeto foi desenvolvido como parte do **Desafio Fórum Hub**, inspirado no Fórum da Alura. O objetivo foi construir uma **API REST** utilizando **Java 17 com Spring Boot**, simulando as principais funcionalidades de um fórum de dúvidas, onde pessoas usuárias podem criar, listar, atualizar e deletar tópicos, sempre respeitando as regras de autenticação e autorização.

## 🚀 Funcionalidades

* Cadastro de usuários
* Autenticação via **JWT (Bearer Token)**
* Criação de tópicos (apenas usuários autenticados)
* Listagem de tópicos (todos os usuários)
* Detalhamento de um tópico por ID
* Atualização de tópicos (apenas pelo autor do tópico)
* Exclusão de tópicos (apenas pelo autor)
* Associação entre **usuário, curso e tópico**
* Registro automático da **data de criação** do tópico

## 🛠️ Tecnologias Utilizadas

* **Java 17**
* **Spring Boot** (Web, Data JPA, Security)
* **Hibernate**
* **JWT (JSON Web Token)**
* **Maven**
* **Banco de Dados H2** (pode ser configurado outro banco)

## 📂 Estrutura da Aplicação

* `Usuario` → representa a pessoa usuária cadastrada
* `Curso` → cada tópico está vinculado a um curso
* `Topico` → contém título, mensagem, autor, curso e data de criação
* `Autenticação` → garante que apenas usuários logados possam criar, atualizar ou deletar tópicos

## ⚙️ Como Executar o Projeto

1. Clone o repositório:

   ```bash
   git clone https://github.com/seu-usuario/forum-hub.git
   cd forum-hub
   ```
2. Compile e execute com Maven:

   ```bash
   mvn spring-boot:run
   ```
3. Acesse a API:

   * URL base: `http://localhost:8080`

## 🔑 Autenticação

O login deve ser realizado via endpoint de autenticação, que retorna um **Bearer Token**. Esse token deve ser informado no **header Authorization** das requisições protegidas:

```
Authorization: Bearer seu_token_aqui
```

## 📌 Endpoints Principais

* **Autenticação**

   * `POST /auth/login` → retorna o token JWT
* **Usuários**

   * `POST /usuarios` → cadastrar novo usuário
* **Tópicos**

   * `GET /topicos` → lista todos os tópicos
   * `GET /topicos/{id}` → detalhes de um tópico específico
   * `POST /topicos` → cria um novo tópico (autenticado)
   * `PUT /topicos/{id}` → atualiza um tópico (somente autor)
   * `DELETE /topicos/{id}` → remove um tópico (somente autor)

## 🧪 Testando no Insomnia/Postman

1. Autenticar usuário e copiar o token JWT.
2. Adicionar token no header `Authorization` em todas as requisições protegidas.
3. Testar criação, atualização e exclusão de tópicos seguindo as regras de negócio.

## 📖 Regras de Negócio Importantes

* Apenas **usuários cadastrados** podem criar tópicos.
* Apenas o **autor** pode editar ou excluir seu próprio tópico.
* Todo tópico deve ter:

   * **Título**
   * **Mensagem**
   * **Curso** associado
   * **Data de criação** (definida automaticamente)



