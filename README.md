# iniciando-o-springboot

Repositório de estudos de **Java + Spring Boot + SQL**. Reúne três projetos feitos durante o curso, do primeiro "hello world" até uma API REST com modelagem de banco.

## O que tem aqui

| Pasta | O que é | Stack |
|---|---|---|
| [`aulasspring`](aulasspring) | API REST de e-commerce: usuários, produtos, pedidos, itens e pagamento | Java 17 · Spring Boot 3.3.5 · Spring Data JPA · H2 |
| [`livrariaApi`](livrariaApi) | API de livraria, em construção (por enquanto só a configuração do banco) | Java 21 · Spring Boot 3.3.6 · JPA · PostgreSQL · Lombok |
| [`primeiro_projeto_spring`](primeiro_projeto_spring) | Primeiro projeto do curso | Java 17 · Spring Boot 3.3.5 |

---

## `aulasspring` — API de e-commerce

### Modelo de dados

```
User 1---N Order 1---N OrderItem N---1 Product N---N Category
                  |
                  1---1 Payment
```

- `OrderItem` usa **chave composta** (`OrderItemPK` = pedido + produto).
- `Order.getTotal()` percorre os itens e soma o subtotal.
- O status do pedido fica em `OrderStatus` (`WAITING_PAYMENT`, `PAID`, ...).
- Separação em camadas: `resource` (HTTP) → `service` (regra) → `repository` (JPA).

### Endpoints

| Método | Rota | O que faz |
|---|---|---|
| GET | `/users` | lista os usuários |
| GET | `/users/{id}` | busca usuário por id |
| GET | `/products` | lista os produtos |
| GET | `/products/{id}` | busca produto por id |
| GET | `/orders` | lista os pedidos |
| GET | `/orders/{id}` | busca pedido por id |
| GET | `/categories` | lista as categorias |
| GET | `/categories/{id}` | busca categoria por id |

Só leitura por enquanto: criação e edição são o próximo passo.

### Dados de teste

O perfil `test` roda um `CommandLineRunner` (`TestConfig`) que insere 3 categorias, 5 produtos, 2 usuários, 3 pedidos, 4 itens de pedido e 1 pagamento. Por isso a API já responde com dados na primeira execução.

### Como executar

```bash
cd aulasspring

# Windows
.\mvnw.cmd spring-boot:run

# Linux / macOS
./mvnw spring-boot:run
```

Depois abra <http://localhost:8080/products>.

Console do H2: <http://localhost:8080/h2-console> — JDBC URL `jdbc:h2:mem:testdb`, usuário `sa`, senha em branco.

Exemplo de resposta de `GET /orders/1` (recortado):

```json
{
  "id": 1,
  "moment": "2019-06-20T19:53:07Z",
  "orderStatus": "PAID",
  "client": { "id": 1, "name": "Maria Brow", "email": "maria@gmail.com" },
  "items": [
    { "quantity": 2, "price": 90.5, "subtotal": 181.0,
      "product": { "id": 1, "name": "The Lord of the Rings" } },
    { "quantity": 1, "price": 1250.0, "subtotal": 1250.0,
      "product": { "id": 3, "name": "Macbook Pro" } }
  ],
  "payment": { "id": 1, "moment": "2019-06-20T19:53:07Z" },
  "total": 1431.0
}
```

Próximo passo: criar os endpoints de escrita (POST/PUT/DELETE) e parar de devolver a senha do usuário no JSON.

---

## `livrariaApi` — em construção

Objetivo: API de livraria. Por enquanto existem só a classe `LivrariaApiApplication` e a configuração do banco; ainda não há entidades nem endpoints.

Para rodar, ajuste o `src/main/resources/application.yml`:

```yaml
datasource:
  url: jdbc:postgresql://localhost:5432/Livrariadb   # era jdbc:postgres://
  driver-class-name: org.postgresql.Driver           # era org.postgres.Driver
```

---

## `primeiro_projeto_spring`

Projeto inicial do curso, para entender como uma aplicação Spring Boot sobe.

## Requisitos

- JDK 17 ou superior (`livrariaApi` usa Java 21)
- Maven Wrapper já incluído em cada projeto

## O que pratiquei

- Mapeamento JPA: `@OneToMany`, `@ManyToOne`, `@OneToOne`, `@ManyToMany` e chave composta com `@EmbeddedId`
- Camadas `resource`, `service` e `repository`
- Seed de dados com `CommandLineRunner` por perfil
- Banco em memória com H2 e console web
- Configuração de PostgreSQL com Spring Data JPA
