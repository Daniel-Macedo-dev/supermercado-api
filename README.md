# Supermercado API

API REST desenvolvida em **Java com Spring Boot** para gerenciamento de produtos de supermercado.  
O projeto foi criado para praticar conceitos de **Programação Orientada a Objetos**, como **herança**, **polimorfismo**, **encapsulamento** e uso de **DTOs**, além de operações de persistência com **JPA**.

---

## Visão Geral

A **Supermercado API** foi desenvolvida como um projeto backend para gerenciamento de produtos, com foco em organização em camadas e modelagem orientada a objetos.

O sistema permite:

- cadastrar produtos
- listar produtos cadastrados
- buscar produtos por ID
- atualizar informações
- remover produtos
- trabalhar com especialização de produtos por herança
- utilizar H2 em desenvolvimento e MySQL em ambiente Docker

---

## Tecnologias Utilizadas

- **Java 21**
- **Spring Boot 3.5.4**
- **Spring Web**
- **Spring Data JPA**
- **H2 Database**
- **MySQL**
- **Lombok**
- **Maven**
- **Docker**
- **Docker Compose**
- **Postman**

---

## Estrutura do Projeto

O projeto foi organizado para separar responsabilidades e facilitar manutenção.

### Estrutura principal

- `controller` — endpoints REST da aplicação
- `service` — regras de negócio
- `dto` — objetos de transferência de dados
- `entities` — entidades do domínio
- `repository` — repositórios JPA
- `resources` — configurações da aplicação

---

## Funcionalidades

- Cadastro de produtos
- Listagem de produtos
- Consulta por ID
- Atualização de produtos
- Exclusão de produtos
- Especialização de produtos com herança
- Aplicação de polimorfismo no domínio
- Uso de DTOs para troca de dados
- Persistência com H2 em desenvolvimento
- Suporte a MySQL em ambiente Docker

---

## Conceitos Aplicados

Este projeto foi construído com foco em prática de:

- **Herança**
- **Polimorfismo**
- **Encapsulamento**
- **DTOs**
- **Arquitetura em camadas**
- **Persistência com JPA**

---

## Endpoints

O projeto expõe endpoints de CRUD para produtos.

### Produtos

| Método | Endpoint | Descrição |
|--------|----------|-----------|
| GET | `/produtos` | Lista os produtos cadastrados |
| GET | `/produtos/{id}` | Busca um produto por ID |
| POST | `/produtos` | Cadastra um novo produto |
| PUT | `/produtos/{id}` | Atualiza um produto existente |
| PATCH | `/produtos/{id}` | Atualiza campos de um produto |
| DELETE | `/produtos/{id}` | Remove um produto |

---

## Como Executar o Projeto

### Pré-requisitos

Antes de iniciar, tenha instalado:

- **Java 21**
- **Maven**
- **Docker** *(opcional, para MySQL)*
- **Docker Compose** *(opcional)*

---

## Executando com H2 (desenvolvimento)

### 1. Clone o repositório

```bash
git clone https://github.com/Daniel-Macedo-dev/supermercado-api.git
cd supermercado-api/supermercado-api   # o projeto Maven fica na subpasta
```

### 2. Execute o projeto

```bash
./mvnw spring-boot:run
```

### 3. Acesse a aplicação

```text
http://localhost:8080
```

### 4. Acesse o H2 Console (opcional)

```text
http://localhost:8080/h2-console
```

### Configuração do H2

* **JDBC URL:** `jdbc:h2:mem:supermercado`
* **Usuário:** `Daniel`
* **Senha:** deixar em branco

---

## Executando com MySQL via Docker

### Subir os containers

Dentro de `supermercado-api/supermercado-api`, onde ficam o `Dockerfile` e o `docker-compose.yml`, copie `.env.example` para `.env` e troque os valores de `MYSQL_PASSWORD` (senha do usuário `supermercado_user`) e `MYSQL_ROOT_PASSWORD` (senha do root). O `docker-compose` lê o `.env` automaticamente e não sobe sem essas variáveis.

```bash
cp .env.example .env   # edite o .env
docker-compose build
docker-compose up -d
```

### Comportamento esperado

* um container para o **MySQL**
* um container para a **API Spring Boot**
* API disponível em `http://localhost:8080`
* MySQL acessível em `localhost:3306`

---

## Testando com Postman

Você pode testar os endpoints com requisições para:

```text
http://localhost:8080/produtos
```

Métodos principais:

* `GET`
* `POST`
* `PUT`
* `PATCH`
* `DELETE`

---

## Objetivos do Projeto

Este projeto foi desenvolvido com foco em:

* prática de backend com Java e Spring Boot
* aplicação de conceitos de POO
* uso de JPA com bancos diferentes por ambiente
* organização da lógica em camadas
* composição de portfólio com CRUD orientado a objetos

---

## Contribuições

Contribuições são bem-vindas.
Abra uma issue ou pull request para sugerir melhorias, correções ou novas funcionalidades.

---

## Licença

Este projeto está licenciado sob a **MIT License**. Veja o arquivo `LICENSE` para mais detalhes.
