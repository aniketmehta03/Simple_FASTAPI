# Learned: Basic FastAPI

This project contains exercises where I learned the basics of FastAPI.

What I learned
- Creating a FastAPI app and mounting routes
- Path and query parameters
- Request bodies with Pydantic models
- Response models and validation
- Running the app with Uvicorn

Quick example

```python
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI()

class Item(BaseModel):
	name: str
	price: float

@app.get("/")
def read_root():
	return {"message": "Hello, FastAPI!"}

@app.post("/items/")
def create_item(item: Item):
	return {"item": item}
```

Run locally

```bash
pip install fastapi uvicorn
uvicorn fastapi_simple:app --reload
```

Try requests

```bash
curl http://127.0.0.1:8000/
curl -X POST "http://127.0.0.1:8000/items/" -H "Content-Type: application/json" -d '{"name":"apple","price":0.5}'
```

Resources
- Official docs: https://fastapi.tiangolo.com/

Notes
- This README documents that I learned the core FastAPI concepts listed above.
