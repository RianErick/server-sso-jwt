<div align="center">

# 🔐 Server JWT

**Autenticação stateless com JWT em Spring Boot + Spring Security.**

![Java 17](https://img.shields.io/badge/Java_17-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?style=for-the-badge&logo=springsecurity&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)

</div>

---

## ✨ O que tem

- Cadastro e login de usuários com senha criptografada (**BCrypt**).
- Emissão e validação de **JWT** (`java-jwt`), com filtro próprio no Spring Security.
- API sem sessão: toda rota protegida exige `Authorization: Bearer <token>`.
- CRUD de usuários protegido, migrações com **Flyway** e Postgres via Docker Compose.

## 🔌 Endpoints

| Método | Rota | Acesso |
|---|---|---|
| `POST` | `/auth/create` | público: cria credencial |
| `POST` | `/auth/login` | público: devolve o token |
| `GET` | `/user` · `/user/find/{id}` | autenticado |
| `POST` / `PUT` / `DELETE` | `/user` · `/user/{id}` | autenticado |

## 🚀 Rodar

```bash
docker compose up -d                      # Postgres em localhost:5432
export JWT_SECRET=um-segredo-bem-grande   # chave de assinatura do token
./mvnw spring-boot:run
```

Exemplo:

```bash
curl -X POST localhost:8080/auth/login -H 'Content-Type: application/json' \
     -d '{"user":"admin","password":"123"}'
```

## 🏗️ Fluxo

```
cliente ── POST /auth/login ──► AuthController ── valida senha ──► TokenService gera JWT
cliente ── Bearer <jwt> ──────► SecurityFilter ── valida token ──► SecurityContext ──► UserController
```
