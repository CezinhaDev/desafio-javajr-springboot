# Desafio Java Jr — API de Tarefas (ToDo List)

API REST de lista de tarefas desenvolvida como desafio Java Júnior, com Spring Boot, aplicando boas práticas de programação (SOLID, DRY, YAGNI e KISS) e CRUD sobre a entidade `Todo`.

## Tecnologias

- Java 17
- Spring Boot 3.1.1
- Spring Web
- Spring Data JPA / Hibernate
- Spring Validation (Bean Validation)
- springdoc-openapi 2.1.0 (Swagger UI)
- MySQL Connector/J e H2 (drivers presentes no `pom.xml` — veja a observação sobre o banco abaixo)
- Maven (com Maven Wrapper)

## Pré-requisitos

- JDK 17
- Um banco de dados configurado conforme a seção abaixo

## ⚠️ Configuração do banco de dados (inconsistência atual)

Hoje há uma divergência entre o `pom.xml` e o `application.properties`:

- O `pom.xml` traz os drivers do **MySQL** e do **H2**, mas **não** traz o driver do PostgreSQL.
- O `application.properties` aponta para **PostgreSQL** (`jdbc:postgresql://localhost:5432/todolist`).

Do jeito que está, a aplicação não sobe com essa configuração. Para rodar, escolha uma das opções:

1. **Usar PostgreSQL:** adicione a dependência `org.postgresql:postgresql` ao `pom.xml`, crie o banco `todolist` e ajuste usuário/senha no `application.properties` (sem versionar senha real).
2. **Usar MySQL ou H2:** ajuste a URL, o driver e o dialeto no `application.properties` para um dos drivers já presentes no `pom.xml`. Exemplo com H2 em memória:

```properties
spring.datasource.url=jdbc:h2:mem:todolist
spring.datasource.driver-class-name=org.h2.Driver
spring.datasource.username=sa
spring.datasource.password=
spring.jpa.hibernate.ddl-auto=update
```

## Como rodar

```bash
git clone https://github.com/CezinhaDev/desafio-javajr-springboot.git
cd desafio-javajr-springboot
./mvnw spring-boot:run
```

A API sobe, por padrão, em `http://localhost:8080`. A documentação Swagger UI gerada pelo springdoc fica disponível no caminho padrão da dependência (`/swagger-ui/index.html`).

## Endpoints

| Método | Endpoint | Descrição |
| --- | --- | --- |
| POST | `/todos` | Cria uma tarefa (retorna `201 Created` e a lista atualizada) |
| GET | `/todos` | Lista as tarefas |
| PUT | `/todos/{id}` | Atualiza a tarefa e retorna a lista atualizada |
| DELETE | `/todos/{id}` | Remove a tarefa e retorna a lista atualizada |

Campos de uma tarefa (`Todo`): `id`, `nome` (obrigatório), `descricao` (obrigatória), `realizado` e `prioridade`.

Exemplo:

```bash
curl -X POST http://localhost:8080/todos \
  -H "Content-Type: application/json" \
  -d '{
        "nome": "Estudar Spring Boot",
        "descricao": "Revisar JPA e validação",
        "realizado": false,
        "prioridade": 1
      }'
```
