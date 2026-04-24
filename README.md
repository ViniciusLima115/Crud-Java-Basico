# CRUD de Usuários — Spring Boot

API REST para gerenciamento de usuários construída com Spring Boot, JPA e banco de dados H2 em memória.

---

## Tecnologias

| Tecnologia | Versão |
|---|---|
| Java | 26 |
| Spring Boot | 4.0.5 |
| Spring Data JPA | — |
| H2 Database | in-memory |
| Lombok | — |
| Maven | — |

---

## Arquitetura

O projeto segue uma estrutura em camadas:

```
src/main/java/com/vinicius/crud_usuario/
├── controller/
│   └── UsuarioController.java   # Endpoints REST
├── business/
│   └── UsuarioService.java      # Regras de negócio
└── infrastructure/
    ├── entitys/
    │   └── Usuario.java         # Entidade JPA
    └── repository/
        └── UsuarioRepository.java
```

---

## Endpoints

Base URL: `http://localhost:8081`

### Criar usuário
```
POST /usuario
Content-Type: application/json

{
  "email": "joao@email.com",
  "nome": "João Silva"
}
```

### Buscar usuário por e-mail
```
GET /usuario?email=joao@email.com
```

### Atualizar usuário por ID
```
PUT /usuario?id=1
Content-Type: application/json

{
  "email": "novo@email.com",
  "nome": "João Atualizado"
}
```

### Deletar usuário por e-mail
```
DELETE /usuario?email=joao@email.com
```

---

## Modelo de dados

| Campo | Tipo | Restrição |
|---|---|---|
| id | Integer | PK, auto gerado |
| email | String | único |
| nome | String | — |

---

## Como executar

**Pré-requisitos:** Java 26+ e Maven instalados.

```bash
# Clonar o repositório
git clone https://github.com/ViniciusLima115/Crud-Java-Basico.git
cd Crud-Java-Basico

# Executar
./mvnw spring-boot:run
```

A aplicação sobe em `http://localhost:8081`.

### Console H2

O banco de dados em memória pode ser acessado via browser:

```
URL:      http://localhost:8081/h2-console
JDBC URL: jdbc:h2:mem:usuarios
Usuário:  admin
Senha:    admin
```

---

## Autor

**Vinicius Lima**  
[github.com/ViniciusLima115](https://github.com/ViniciusLima115)
