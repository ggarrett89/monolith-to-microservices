# Aula 4 — Domínio Users

## Objetivo

Ver o padrão de quatro arquivos aplicado ao domínio mais simples: usuários.

## models.py — a tabela

```python
class User(Base):
    __tablename__ = "users"
    id = Column(Integer, primary_key=True, index=True)
    name = Column(String, nullable=False)
    email = Column(String, unique=True, nullable=False, index=True)
```

Herda de `Base` (a da aula 3). `email` é único, então o banco recusa dois
usuários com o mesmo e-mail.

## schemas.py — entrada e saída

```python
class UserCreate(BaseModel):
    name: str
    email: EmailStr          # valida o formato do e-mail

class UserResponse(BaseModel):
    id: int
    name: str
    email: str
    model_config = {"from_attributes": True}
```

Há dois formatos de propósito: `UserCreate` é o que o cliente **envia**;
`UserResponse` é o que a API **devolve**. O `from_attributes=True` deixa o
Pydantic montar a resposta a partir do objeto `User` do banco.

## service.py — a regra de negócio

```python
def create_user(db: Session, data: UserCreate) -> User:
    user = User(name=data.name, email=data.email)
    db.add(user)
    db.commit()
    db.refresh(user)       # recarrega para obter o id gerado
    return user

def get_user(db: Session, user_id: int) -> User | None: ...
def list_users(db: Session) -> list[User]: ...
```

Repare: o service recebe a sessão `db` pronta e **não sabe nada de HTTP**. Ele
só cuida da regra.

## router.py — as rotas

```python
router = APIRouter(prefix="/users", tags=["Users"])

@router.post("", response_model=UserResponse, status_code=201)
def create_user(data: UserCreate, db: Session = Depends(get_db)):
    return service.create_user(db, data)

@router.get("/{user_id}", response_model=UserResponse)
def get_user(user_id: int, db: Session = Depends(get_db)):
    user = service.get_user(db, user_id)
    if not user:
        raise HTTPException(status_code=404, detail="User not found")
    return user
```

O router recebe a sessão via `Depends(get_db)`, chama o service e, quando algo
não existe, traduz isso em `404`. É a única camada que fala a "língua do HTTP".

## Verificação

1. Qual a diferença entre `UserCreate` e `UserResponse`?
2. Em que camada aparece o `HTTPException(404)` e por quê?
3. O que `db.refresh(user)` faz depois de criar o usuário?

## Próxima aula

[Aula 5 — Domínio Products](aula-05-dominio-products.md)
