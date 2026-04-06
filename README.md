# 🏥 Pydantic Patients Project (FastAPI + Pydantic)

A simple yet powerful backend project demonstrating **data validation using Pydantic** and **API development using FastAPI**. This project models patient data with strict validation rules and showcases how to handle structured data efficiently.

---

## 🚀 Features

* ✅ Data validation using **Pydantic**
* ✅ Type-safe models with constraints
* ✅ Email and URL validation
* ✅ Optional and required fields handling
* ✅ Structured nested data (contact details)
* ✅ Ready to integrate with **FastAPI**
* ✅ Clean and beginner-friendly code

---

## 📂 Project Structure

```
Pydantic/
│── pydant.py          # Main file with Pydantic model
│── README.md          # Project documentation
│── .gitignore         # Ignore unnecessary files
```

---

## 🧠 Pydantic Model Overview

The project defines a `Patient` model with strict validation rules:

### 🔹 Fields:

* **name** → String (max 50 characters)
* **email** → Valid email format
* **linkedin_url** → Valid URL
* **age** → Integer (0 < age < 120)
* **weight** → Float (strict, must be > 0)
* **married** → Boolean (optional)
* **allergies** → Optional list (max 5 items)
* **contact_details** → Dictionary (e.g., phone, address)

---

## 📌 Example Code

```python
from pydantic import BaseModel, EmailStr, AnyUrl, Field
from typing import List, Dict, Optional, Annotated

class Patient(BaseModel):
    name: Annotated[str, Field(max_length=50)]
    email: EmailStr
    linkedin_url: AnyUrl
    age: int = Field(gt=0, lt=120)
    weight: Annotated[float, Field(gt=0, strict=True)]
    married: Annotated[bool, Field(default=None)]
    allergies: Optional[List[str]] = None
    contact_details: Dict[str, str]
```

---

## ▶️ How to Run

### 1. Clone the repository

```bash
git clone https://github.com/samt439/Pydantic-patients-project.git
cd Pydantic-patients-project
```

### 2. Create virtual environment

```bash
python -m venv .venv
```

### 3. Activate environment

**Windows (PowerShell):**

```bash
.venv\Scripts\activate
```

### 4. Install dependencies

```bash
pip install pydantic fastapi uvicorn
```

### 5. Run the script

```bash
python pydant.py
```

---

## ⚡ FastAPI Integration (Optional)

You can easily extend this project into an API:

```python
from fastapi import FastAPI

app = FastAPI()

@app.post("/patient/")
def create_patient(patient: Patient):
    return {"message": "Patient created", "data": patient}
```

Run server:

```bash
uvicorn main:app --reload
```

---

## 📊 Example Input

```json
{
  "name": "Nitish",
  "email": "abc@gmail.com",
  "linkedin_url": "http://linkedin.com/1322",
  "age": 30,
  "weight": 75.2,
  "contact_details": {
    "phone": "2353462"
  }
}
```

---

## ❗ Validation Example

If invalid data is passed:

* Wrong email → ❌ Error
* Age > 120 → ❌ Error
* Invalid URL → ❌ Error

Pydantic automatically raises validation errors.

---

## 🛠️ Tech Stack

* Python 🐍
* Pydantic
* FastAPI
* Uvicorn

---

## 🎯 Use Cases

* Backend API development
* Data validation layer
* Healthcare apps (patient management)
* Learning FastAPI + Pydantic

---

## 📌 Future Improvements

* Add database integration (PostgreSQL / MongoDB)
* Add authentication (JWT)
* Build full CRUD APIs
* Dockerize the project

---

## 🤝 Contributing

Contributions are welcome! Feel free to fork and improve the project.

---

## 📄 License

This project is open-source and free to use.

---

## 💡 Author

**Samta**
Aspiring GenAI & Backend Developer 🚀

---
