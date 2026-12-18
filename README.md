# Biblioteca API

API REST para gerenciar uma biblioteca: pessoas, livros e empréstimos, com autenticação JWT. Projeto desenvolvido na trilha de back-end da Emakers Jr.

## Tecnologias
- Java 17 e Spring Boot 3.5
- Spring Security + JWT (jjwt)
- Spring Data JPA + MySQL
- Flyway (migrations)
- springdoc-openapi (Swagger)
- Docker
- Integração com a API pública ViaCEP

## Arquitetura
O código segue a divisão em camadas do Spring:

```
controller  → recebe a requisição HTTP e devolve a resposta
service     → regras de negócio (ex.: preencher endereço pelo CEP, devolver livro)
repository  → acesso ao banco com Spring Data JPA
model       → entidades: Pessoa, Livro, Emprestimo
config      → segurança (SecurityConfig, JwtFilter) e RestTemplate
exception   → tratamento global de erros
```

Fluxo de uma requisição autenticada:

```
cliente → JwtFilter (valida o token) → controller → service → repository → MySQL
```

O esquema do banco é criado pelo Flyway (`src/main/resources/db/migration`), e o Hibernate só valida (`ddl-auto=validate`).

## Endpoints

| Método | Rota | Descrição | Autenticação |
|---|---|---|---|
| POST | `/auth/login` | Faz login e devolve o token JWT | Não |
| POST | `/pessoas` | Cadastra uma pessoa (endereço preenchido pelo CEP via ViaCEP) | Não |
| GET | `/pessoas` | Lista pessoas | Sim |
| PUT | `/pessoas/{id}` | Atualiza uma pessoa | Sim |
| DELETE | `/pessoas/{id}` | Remove uma pessoa | Sim |
| GET | `/livros` | Lista livros | Sim |
| POST | `/livros` | Cadastra um livro | Sim |
| PUT | `/livros/{id}` | Atualiza um livro | Sim |
| DELETE | `/livros/{id}` | Remove um livro | Sim |
| GET | `/emprestimos` | Lista empréstimos | Sim |
| POST | `/emprestimos` | Registra um empréstimo | Sim |
| PUT | `/emprestimos/{id}/devolver` | Marca o livro como devolvido | Sim |
| DELETE | `/emprestimos/{id}` | Remove um empréstimo | Sim |

Nas rotas autenticadas, envie o token no cabeçalho:

```
Authorization: Bearer <token>
```

A documentação interativa fica em `http://localhost:8080/swagger-ui/index.html`.

## Como rodar

Pré-requisitos: Java 17, MySQL com um banco chamado `biblioteca` e, se quiser, Docker.

1. Ajuste a conexão com o banco e a chave do JWT em `backend/biblioteca-api/src/main/resources/application.properties`.
2. Suba a aplicação:

```bash
cd backend/biblioteca-api
./mvnw spring-boot:run
```

### Com Docker

```bash
cd backend/biblioteca-api
./mvnw clean package -DskipTests
docker build -t biblioteca-api .
docker run -p 8080:8080 biblioteca-api
```

Dentro do container, a aplicação acessa o MySQL da sua máquina por `host.docker.internal:3306`.
