# Todo List API

## Tecnologias

- Spring Boot
- Spring MVC
- Spring Data JPA
- SpringDoc OpenAPI 3
- PostgreSQL

## Práticas adotadas

- SOLID, DRY, YAGNI, KISS
- API REST
- Consultas com Spring Data JPA
- Injeção de Dependências
- Tratamento de respostas de erro
- Geração automática do Swagger com a OpenAPI 3

## Como Executar

Clonar repositório git

Construir o projeto:
```
$ ./mvnw clean package
```

Executar a aplicação:
```
$ java -jar target/todo-list-0.0.1-SNAPSHOT.jar
```

A API poderá ser acessada em localhost:8080. O Swagger poderá ser visualizado em localhost:8080/swagger-ui.html

## API Endpoints

| Método | URL | Descrição |
|--------|-----|-----------|
| GET | `/todos` | Lista todas as tarefas |
| POST | `/todos` | Cria uma nova tarefa |
| PUT | `/todos` | Atualiza uma tarefa |
| DELETE | `/todos/{id}` | Remove uma tarefa |
