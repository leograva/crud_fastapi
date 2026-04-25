# CRUD FastAPI

API RESTful para gerenciamento de cursos, construída com FastAPI e SQLAlchemy.

## 🚀 Tecnologias

- **FastAPI** — Framework web moderno e performático
- **SQLAlchemy** — ORM para manipulação do banco de dados
- **SQLite** — Banco de dados leve e embarcado
- **Pydantic** — Validação de dados e serialização
- **Uvicorn** — Servidor ASGI de alta performance

## 📋 Pré-requisitos

- Python 3.14+
- [Poetry](https://python-poetry.org/) — Gerenciador de dependências

## ⚙️ Instalação

```bash
# Instalar as dependências
poetry install
```

## ▶️ Executando o projeto

```bash
# Iniciar o servidor de desenvolvimento
poetry run uvicorn src.main:app --reload
```

A API estará disponível em: `http://127.0.0.1:8000`

## 📚 Endpoints

| Método | Endpoint | Descrição |
|--------|----------|-----------|
| `GET` | `/api/cursos` | Listar todos os cursos |
| `GET` | `/api/cursos/{id}` | Buscar curso por ID |
| `POST` | `/api/cursos` | Criar novo curso |
| `PUT` | `/api/cursos/{id}` | Atualizar curso |
| `DELETE` | `/api/cursos/{id}` | Excluir curso |

### Modelo do Curso

```json
{
  "titulo": "string",
  "descricao": "string",
  "carga_horaria": 0,
  "qtd_exercicios": 0
}
```

## 📖 Documentação Interativa

Acesse a documentação automática da API:

- **Swagger UI**: `http://127.0.0.1:8000/docs`
- **ReDoc**: `http://127.0.0.1:8000/redoc`

## 📄 Licença

MIT