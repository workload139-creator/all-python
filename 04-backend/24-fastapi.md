# 24 — FastAPI

Install with `python -m pip install fastapi uvicorn`.

```python
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel

app = FastAPI(title="Learning API")
tasks = {}

class TaskCreate(BaseModel):
    title: str

@app.get("/")
def home():
    return {"message": "Hello"}

@app.post("/tasks/{task_id}")
def create_task(task_id: int, payload: TaskCreate):
    if task_id in tasks:
        raise HTTPException(409, "Already exists")
    tasks[task_id] = payload.title
    return {"id": task_id, "title": payload.title}
```

Run `uvicorn main:app --reload`; explore `/docs`. This in-memory demo loses data on restart and is not production-ready. Learn routes, schemas, validation, dependencies, database sessions and API tests.

**Practice:** add list/read/update/delete; validate title; test 404/409.

**Mini project:** task CRUD API with persistence and automated tests.
