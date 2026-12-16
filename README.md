# TaskFlow API

![CI](https://github.com/ruppenthalJVdev/taskflow-api/actions/workflows/ci.yml/badge.svg)
![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.115-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Tests](https://img.shields.io/badge/tests-25%20passing-brightgreen?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)
![Code style](https://img.shields.io/badge/code%20style-Ruff-261230?style=for-the-badge)

API REST de gerenciamento de tarefas com **autenticação JWT**, **isolamento por usuário**, **25 testes automatizados** e **CI/CD** — projeto de estudo focado em fundamentos de desenvolvimento Back-End com Python e SQL.

> Status: 🚧 em desenvolvimento e estudo ativo

> **Nota honesta:** este projeto foi gerado com apoio de um agente de IA, para teste e estudo. Estou revisando e aprendendo cada parte dele — minha base hoje é Python básico. Não é um projeto que eu tenha construído do zero sozinho.

## 📸 Documentação interativa

Ao rodar a aplicação localmente, a documentação OpenAPI fica disponível em <http://localhost:8000/docs> (Swagger UI) e <http://localhost:8000/redoc> (ReDoc).

## 🎯 O problema que resolve

Organizar tarefas em planilhas e apps de bloco de notas é comum, mas esses sistemas não estão acessíveis via API, não oferecem autenticação e são difíceis de integrar com outros serviços. O TaskFlow centraliza tarefas em uma API REST simples, documentada e testada, pronta para ser consumida por um front-end ou outro serviço.

## ✨ Funcionalidades

- ✅ Cadastro de usuário com senha protegida por hash **bcrypt** (com validação do limite de 72 bytes)
- ✅ Login com **JWT** (`OAuth2PasswordRequestForm`) e rejeição de token expirado ou inválido
- ✅ CRUD completo de tarefas (`POST`, `GET`, `PATCH`, `DELETE`)
- ✅ **Isolamento de dados**: cada usuário só acessa, edita e remove as próprias tarefas
- ✅ Listagem paginada (`skip` / `limit`) com filtro opcional por status (`completed`)
- ✅ Preenchimento e limpeza automática de `completed_at` ao concluir ou reabrir uma tarefa
- ✅ Endpoint de health check (`/health`) para verificação de status
- ✅ Documentação automática via OpenAPI/Swagger e validação com Pydantic v2
- ✅ 25 testes automatizados com cobertura (`pytest` + `pytest-cov`)
- ✅ CI no GitHub Actions com lint (`Ruff`), tipagem estrita (`mypy`) e testes a cada push/PR

## 🔌 Endpoints da API

| Método | Rota | Auth | Descrição |
| :--- | :--- | :---: | :--- |
| `GET` | `/` | Não | Informações básicas da API e link para `/docs` |
| `GET` | `/health` | Não | Health check (`status` e `version`) |
| `POST` | `/auth/register` | Não | Registra novo usuário (`201 Created` / `409 Conflict`) |
| `POST` | `/auth/login` | Não | Autentica via formulário OAuth2 e retorna token JWT |
| `GET` | `/auth/me` | Sim | Retorna os dados públicos do usuário autenticado |
| `POST` | `/tasks` | Sim | Cria uma nova tarefa (`201 Created`) |
| `GET` | `/tasks` | Sim | Lista tarefas com paginação (`skip`, `limit`) e filtro (`completed`) |
| `GET` | `/tasks/{task_id}` | Sim | Busca uma tarefa específica do usuário |
| `PATCH` | `/tasks/{task_id}` | Sim | Atualiza parcialmente título, descrição ou status |
| `DELETE` | `/tasks/{task_id}` | Sim | Remove uma tarefa do usuário (`204 No Content`) |

## 🛠️ Tecnologias

| Camada | Tecnologia |
| :--- | :--- |
| Linguagem | Python 3.11+ |
| Framework | FastAPI |
| Banco de dados | SQLite (dev) / SQLAlchemy 2.0 (ORM, pronto para PostgreSQL) |
| Autenticação | JWT (`python-jose`) + hash de senha com `bcrypt` diretamente |
| Validação | Pydantic v2 + `pydantic-settings` |
| Testes | `pytest` + `pytest-cov` + `httpx` |
| Qualidade | Ruff (lint + format) + mypy (tipagem estrita) |
| CI | GitHub Actions |

## 🏗️ Estrutura do projeto

```text
taskflow-api/
├── src/
│   └── taskflow/
│       ├── api/
│       │   ├── deps.py            # dependências de auth e sessão
│       │   └── routes/
│       │       ├── auth.py        # register, login, me
│       │       └── tasks.py       # CRUD de tarefas
│       ├── core/
│       │   ├── config.py          # settings via variáveis de ambiente
│       │   ├── database.py        # engine, sessão, Base
│       │   └── security.py        # bcrypt + JWT
│       ├── models.py              # User e Task (SQLAlchemy ORM)
│       ├── schemas.py             # contratos de entrada/saída (Pydantic v2)
│       └── main.py                # app FastAPI, middlewares, / e /health
├── tests/
│   ├── conftest.py                # fixtures e SQLite em memória
│   ├── test_auth.py               # 12 testes (health check e autenticação)
│   └── test_tasks.py              # 13 testes (CRUD e isolamento por usuário)
├── .github/workflows/ci.yml       # Ruff + mypy + pytest
├── .env.example
└── pyproject.toml
```

## 🚀 Como executar

**Pré-requisitos:** Python 3.11 ou superior.

```bash
# 1. Clone e entre na pasta
git clone https://github.com/ruppenthalJVdev/taskflow-api.git
cd taskflow-api

# 2. Crie o ambiente virtual
python3 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate

# 3. Instale as dependências
pip install -e ".[dev]"

# 4. Configure as variáveis de ambiente
cp .env.example .env

# 5. Suba a aplicação
uvicorn taskflow.main:app --reload
```

Acesse <http://localhost:8000/docs> para testar os endpoints pela interface.

## 📡 Exemplos de uso

### Registrar e autenticar

```bash
# Registrar
curl -X POST http://localhost:8000/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email":"voce@exemplo.com","full_name":"João Victor","password":"minha-senha-123"}'

# Login (retorna o token JWT)
curl -X POST http://localhost:8000/auth/login \
  -d "username=voce@exemplo.com&password=minha-senha-123"
```

### Criar, listar e concluir tarefas

```bash
TOKEN=seu-token-aqui

# Criar tarefa
curl -X POST http://localhost:8000/tasks \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"title":"Estudar Python","description":"Revisar SQLAlchemy e testes"}'

# Listar tarefas pendentes
curl "http://localhost:8000/tasks?completed=false" \
  -H "Authorization: Bearer $TOKEN"

# Concluir tarefa
curl -X PATCH http://localhost:8000/tasks/1 \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"completed":true}'

# Listar tarefas concluídas
curl "http://localhost:8000/tasks?completed=true" \
  -H "Authorization: Bearer $TOKEN"
```

## 🧪 Testes e qualidade

```bash
pytest                    # roda os 25 testes com relatório de cobertura
pytest --cov-report=html  # gera relatório HTML em htmlcov/
ruff check .              # lint
ruff format --check .     # verifica formatação
mypy src                  # verificação de tipos
```

## 🧠 Decisões de projeto

- **`bcrypt` direto em vez de `passlib`:** `passlib` está sem manutenção desde 2020 e apresenta incompatibilidades com versões recentes do `bcrypt`. Além disso, o schema valida o limite de 72 bytes para evitar truncamento silencioso de senhas.
- **SQLAlchemy 2.0 com `Mapped`/`mapped_column`:** sintaxe mais tipada e idiomática que o `declarative_base` clássico, facilitando verificação estática com `mypy`.
- **Estrutura preparada para crescimento:** as queries ficam concentradas nas rotas de forma enxuta, podendo ser extraídas para uma camada `repositories/` sem quebrar os contratos HTTP.
- **`404` em vez de `403` para recursos de outro usuário:** evita vazar a existência de registros pertencentes a outras contas.
- **Configuração via `pydantic-settings`:** segredos e URL do banco vêm de variáveis de ambiente (`.env`), facilitando alternar entre SQLite local e PostgreSQL.
- **Testes isolados com SQLite em memória e `StaticPool`:** garante execução rápida e determinística sem depender de banco externo no CI.

## 📄 Licença

Distribuído sob a licença MIT. Veja o arquivo [LICENSE](LICENSE).

## 👤 Autor

**João Victor Amaral Ruppenthal** — [@ruppenthalJVdev](https://github.com/ruppenthalJVdev) · [LinkedIn](https://www.linkedin.com/in/jo%C3%A3o-victor-ruppenthal-3987602a9)

Este projeto faz parte dos meus estudos em Engenharia de Software e Desenvolvimento Back-End com Python e SQL. Contribuições e feedbacks técnicos são bem-vindos!
