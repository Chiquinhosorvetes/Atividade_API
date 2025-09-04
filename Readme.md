# API de Autenticação com JWT + Redis + PostgreSQL

Este projeto foi desenvolvido como atividade prática na disciplina Desenvolvimento de Webservices e API.
A API implementa um fluxo completo de autenticação, incluindo registro, login, rotas protegidas, além de logout seguro com blacklist no Redis e documentação interativa utilizando Swagger.

---

# Para rodar
- npm run docker   # sobe Postgres + Redis
- npm run dev      # sobe a API
- rodar estes dois para rodar a api dentro da pasta raiz no prompt

Para parar de rodar
Se você rodou com npm run dev, no terminal que está rodando o servidor basta pressionar:CTRL + C e depois um npm run docker:down

---

# Funcionalidades

- ✅ Registro de usuário (/auth/register)
- ✅ Login com credenciais válidas (/auth/login)
- ✅ Rotas protegidas com JWT (/protected/*)
- ✅ Logout seguro com Redis (token em blacklist) (/auth/logout)
- ✅ Documentação interativa no Swagger (/api-docs)

---

# Tecnologias Utilizadas

- [Node.js](https://nodejs.org/) + [Express](https://expressjs.com/)
- [PostgreSQL](https://www.postgresql.org/) + [Sequelize](https://sequelize.org/)
- [Redis](https://redis.io/)
- [JWT (Json Web Token)](https://jwt.io/)
- [Docker + Docker Compose](https://www.docker.com/)
- [Swagger (OpenAPI 3.0)](https://swagger.io/)

---
# Fluxo de Autenticação

1. *Registro*
   - POST /auth/register → cria usuário.
2. *Login*
   - POST /auth/login → retorna JWT válido.
3. *Rota protegida*
   - GET /protected/me → requer Authorization: Bearer <token>.
4. *Rota protegida erro*
   - GET /protected/me com o *token antigo* token → 401 Unauthorized.
5. *Logout*
   - POST /auth/logout → token vai para a blacklist do Redis (TTL até o exp).
---

## 📖 Swagger

Acesse: [http://localhost:3000/api-Prints](http://localhost:3000/api-Prints)

Endpoints documentados:
- /auth/register
- /auth/login
- /auth/logout
- /protected/me
- /protected/ping

Rotas protegidas exigem header:
Authorization: Bearer <jwt_token>

---

## ✅ Prints do Fluxo (Postman)

### 1) Registro
![Register](Prints/Registro.png)

### 2) Login (gera token)
![Login](Prints/Login.png)

### 3) Protected (200 OK)
![Protected OK](Prints/Rota_protegida.png)

### 4) Protected (401)
![Unauthorized](Prints/Erro_401.png)

### 5) Logout (token vai para a blacklist)
![Logout](Prints/Logout.png)

---

# Clonar o repositório

```bash
git 