# API de projetos e tarefas (estrutura MVC)

API REST em Node.js e Express para gerenciar usuários, projetos e tarefas, com persistência em MySQL via Sequelize, senhas com bcrypt e login com JWT.

## Sobre

Trabalho acadêmico que evolui uma API REST anterior, que guardava os dados em arrays, para uma versão com banco de dados relacional. O enunciado pedia:

- conexão com MySQL (via XAMPP) usando Sequelize;
- modelos `User`, `Project` e `Task`, com as tabelas criadas por `sequelize.sync()`;
- controllers usando o Sequelize no lugar dos arrays;
- cadastro de usuário com senha criptografada por `bcrypt.hash` e login com `bcrypt.compare` devolvendo um JWT.

O código separa as responsabilidades em camadas:

- **API**: recebe a requisição, chama o controller e devolve o status HTTP;
- **controllers**: validam os campos obrigatórios e acessam o banco;
- **models**: definem as tabelas no Sequelize;
- **server.js**: registra as rotas e sobe o servidor depois do `sync` com o banco.

## Funcionalidades

- Cadastro de usuário com hash de senha (`bcrypt`, 10 salt rounds).
- Login que devolve `{ token }` assinado com JWT.
- Middleware que exige `Authorization: Bearer <token>` em todas as rotas, exceto `/`, `POST /login` e `POST /users`. O token só é aceito se o usuário ainda existir no banco.
- CRUD completo de usuários, projetos e tarefas.
- Validação de campos obrigatórios com mensagens de erro em português.
- Pipeline de segurança no GitHub Actions com o [Horusec](https://github.com/ZupIT/horusec), executado a cada push.

## Endpoints

Erros de validação ou de token voltam com status `400` e o corpo `{ "error": "mensagem" }`. Status de sucesso: `201` na criação, `200` em listagem e atualização, `204` na exclusão.

| Método | Rota | Protegida | O que faz | Corpo |
| --- | --- | --- | --- | --- |
| GET | `/` | Não | Verifica se a aplicação está no ar | — |
| POST | `/users` | Não | Cadastra um usuário | `nome`, `email`, `senha` |
| POST | `/login` | Não | Autentica e devolve `{ token }` | `email`, `senha` |
| GET | `/users` | Sim | Lista os usuários | — |
| PUT | `/users/:id` | Sim | Atualiza um usuário (gera novo hash da senha) | `nome`, `email`, `senha` |
| DELETE | `/users/:id` | Sim | Remove um usuário | — |
| POST | `/projects` | Sim | Cria um projeto | `name`, `descrition` |
| GET | `/projects` | Sim | Lista os projetos | — |
| PUT | `/projects/:id` | Sim | Atualiza um projeto | `name`, `descrition` |
| DELETE | `/projects/:id` | Sim | Remove um projeto | — |
| POST | `/tasks` | Sim | Cria uma tarefa ligada a um projeto e a um usuário | `title`, `status`, `id_project`, `id_user` |
| GET | `/tasks` | Sim | Lista as tarefas | — |
| PUT | `/tasks/:id` | Sim | Atualiza uma tarefa | `title`, `status`, `id_project`, `id_user` |
| DELETE | `/tasks/:id` | Sim | Remove uma tarefa | — |

O campo de descrição do projeto se chama `descrition` no código e no banco, por isso é esse o nome esperado no corpo da requisição.

### Exemplo de uso

```bash
curl -X POST http://localhost:3000/users \
  -H "Content-Type: application/json" \
  -d '{"nome":"Maria","email":"maria@exemplo.com","senha":"minha-senha"}'

curl -X POST http://localhost:3000/login \
  -H "Content-Type: application/json" \
  -d '{"email":"maria@exemplo.com","senha":"minha-senha"}'

curl -X POST http://localhost:3000/projects \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"name":"Site novo","descrition":"Landing page do cliente"}'
```

## Modelo de dados

| Tabela | Campos |
| --- | --- |
| `users` | `id`, `nome`, `email`, `senha` |
| `projects` | `id`, `name`, `descrition` |
| `tasks` | `id`, `title`, `status`, `id_project`, `id_user` |

Uma tarefa pertence a um projeto (`id_project`) e a um usuário (`id_user`). Os vínculos são guardados por esses campos; as associações (`hasMany`/`belongsTo`) ainda não estão declaradas no Sequelize. O Sequelize também adiciona `createdAt` e `updatedAt` em todas as tabelas.

## Tecnologias

| Tecnologia | Uso no projeto |
| --- | --- |
| Node.js | Ambiente de execução |
| Express 5 | Servidor HTTP e rotas |
| Sequelize 6 | ORM e criação das tabelas |
| MySQL (`mysql2`) | Banco de dados |
| bcrypt | Hash de senhas |
| jsonwebtoken | Geração e validação do token JWT |
| GitHub Actions + Horusec | Análise de segurança a cada push |

## Como rodar

Pré-requisitos: Node.js e um servidor MySQL local (por exemplo, o do XAMPP).

1. Crie no MySQL o banco usado pela aplicação (nome, usuário e senha ficam em `src/config/database.js`; ajuste se o seu ambiente for diferente):

   ```sql
   CREATE DATABASE bdprovamvc;
   ```

2. Na raiz do projeto, instale as dependências e suba o servidor:

   ```bash
   npm install
   node src/server.js
   ```

3. A API sobe em `http://localhost:3000` e cria as tabelas na primeira execução.

A chave do JWT vem da variável `JWT_SECRET`: copie `.env.example` para `.env` (na raiz do projeto, de onde a API é iniciada) e preencha antes de subir a API. A conexão com o banco ainda está em `src/config/database.js` (veja "Próximos passos").

## Estrutura de pastas

```
.
├── .github/workflows/main.yml   # Análise de segurança com Horusec
├── package.json
└── src/
    ├── API/                     # Camada HTTP de usuários, projetos e tarefas
    ├── config/database.js       # Conexão Sequelize + MySQL
    ├── controllers/             # Validação e acesso ao banco
    ├── models/                  # Tabelas User, Project e Task
    └── server.js                # Rotas e inicialização
```

## Próximos passos

Melhorias que ainda não estão no código:

- Ler também os dados do banco de variáveis de ambiente.
- Declarar as associações `Project.hasMany(Task)`, `Task.belongsTo(Project)` e `Task.belongsTo(User)`.
- Prefixar as rotas com `/api`, como pede o enunciado (`/api/users`, `/api/login`).
- Aguardar (`await`) o `save()` e o `destroy()` nos controllers antes de responder.
- Adicionar testes automatizados e um script `start` no `package.json`.

## Autor

**Jhonathan Henrique**

- Site: [jhonathanhenrique.com.br](https://jhonathanhenrique.com.br)
- LinkedIn: [linkedin.com/in/jhonathannhenrique](https://www.linkedin.com/in/jhonathannhenrique/)
