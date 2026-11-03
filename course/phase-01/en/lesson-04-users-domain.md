# Lesson 4 — Users domain

## Goal

See the four-file pattern applied to the simplest domain: users.

## models.py — the table

```python
class User(Base):
    __tablename__ = "users"
    id = Column(Integer, primary_key=True, index=True)
    name = Column(String, nullable=False)
    email = Column(String, unique=True, nullable=False, index=True)
```

It inherits from `Base` (Lesson 3). `email` is unique, so the database rejects
two users with the same e-mail.

## schemas.py — input and output

```python
class UserCreate(BaseModel):
    name: str
    email: EmailStr          # validates the e-mail format

class UserResponse(BaseModel):
    id: int
    name: str
    email: str
    model_config = {"from_attributes": True}
```

There are two shapes on purpose: `UserCreate` is what the client **sends**;
`UserResponse` is what the API **returns**. `from_attributes=True` lets Pydantic
build the response from the `User` object loaded from the database.

## service.py — the business logic

```python
def create_user(db: Session, data: UserCreate) -> User:
    user = User(name=data.name, email=data.email)
    db.add(user)
    db.commit()
    db.refresh(user)       # reload to get the generated id
    return user

def get_user(db: Session, user_id: int) -> User | None: ...
def list_users(db: Session) -> list[User]: ...
```

Note: the service receives the ready `db` session and **knows nothing about
HTTP**. It only handles the rule.

## router.py — the routes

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

The router gets the session via `Depends(get_db)`, calls the service, and when
something is missing, turns that into a `404`. It is the only layer that speaks
"HTTP".

## Check yourself

1. What is the difference between `UserCreate` and `UserResponse`?
2. In which layer does `HTTPException(404)` appear, and why?
3. What does `db.refresh(user)` do after creating the user?

## Next lesson

[Lesson 5 — Products domain](lesson-05-products-domain.md)
