# Aula 2 — Dependências

## Objetivo

Conhecer as bibliotecas do projeto e preparar um ambiente para rodar fora do Docker, se quiser.

## O `requirements.txt`

```
fastapi==0.115.0
uvicorn[standard]==0.30.6
sqlalchemy==2.0.35
psycopg2-binary==2.9.9
pydantic[email]==2.9.2
pydantic-settings==2.5.2
python-dotenv==1.0.1
```

| Biblioteca | Para quê |
|---|---|
| `fastapi` | O framework web: rotas, validação, documentação automática |
| `uvicorn` | O servidor que executa a aplicação |
| `sqlalchemy` | O ORM: mapeia classes Python para tabelas |
| `psycopg2-binary` | O driver que conecta o SQLAlchemy ao PostgreSQL |
| `pydantic[email]` | Validação de dados; o extra `[email]` habilita o tipo `EmailStr` |
| `pydantic-settings` | Configuração a partir de variáveis de ambiente |
| `python-dotenv` | Carrega um arquivo `.env` em desenvolvimento |

Repare que todas as versões estão **fixadas** (`==`). Isso evita que uma
atualização de biblioteca quebre o projeto de surpresa.

## Por que `pydantic[email]`

O domínio `users` valida e-mails com o tipo `EmailStr` do Pydantic. Esse tipo
depende de um pacote extra, instalado pelo `[email]`. Sem ele, a aplicação
falha ao iniciar. Essa lição veio de um erro real no laboratório.

## Rodar fora do Docker (opcional)

Não é obrigatório: a aula 10 sobe tudo com Docker. Se quiser rodar na máquina:

```bash
cd monolith-order-system
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Para rodar assim, você também precisa de um PostgreSQL acessível e da variável
`DATABASE_URL` apontando para ele. O caminho mais simples continua sendo o Docker.

## Verificação

1. Qual biblioteca conecta o SQLAlchemy ao PostgreSQL?
2. Por que o `[email]` aparece junto do `pydantic`?
3. Qual a vantagem de fixar as versões com `==`?

## Próxima aula

[Aula 3 — Banco de dados](aula-03-database.md)
