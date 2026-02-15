# Python Virtual Environment & Pydantic – Complete Notes

---

## Day 5 Whiteboard Reference

Whiteboard Link:  
https://www.icloud.com/freeform-copy/D39E6642-FDF4-4BC9-9ACF-2476B35978CB#Pydantic_and_API

---

# Virtual Environment (venv)

## Definition

A Virtual Environment (venv) in Python is an isolated workspace that allows you to install Python packages independently for each project without affecting the global Python installation.

It ensures:

- Dependency isolation  
- Version control  
- Project stability  

---

## Why Virtual Environments Are Needed

### Problem Without venv

Suppose:

- Project A requires Django 3.2  
- Project B requires Django 4.2  

Installing both globally causes dependency conflicts.

### Solution

Each project gets its own environment:

Project A → venv_A → Django 3.2  
Project B → venv_B → Django 4.2  

No conflicts occur.

---

## Real-World Example

### Software Company Scenario

You are working on multiple projects:

- AI project → TensorFlow 2.13  
- DevOps automation → FastAPI + Pydantic  
- Legacy system → Older Flask version  

Without virtual environments:

- Dependency conflicts  
- Deployment failures  
- Broken builds  

With virtual environments:

- Each project isolated  
- Easy deployment  
- Reproducible builds  

---

## Creating a Virtual Environment

### Step 1 — Check Python Installation

python --version  

or

python3 --version  

---

### Step 2 — Create Environment

python -m venv venv  

or

python3 -m venv myenv  

"venv" or "myenv" is simply the environment folder name.

---

## Activating Virtual Environment

### macOS / Linux

source venv/bin/activate  

### Windows CMD

venv\Scripts\activate  

### Windows PowerShell

.\venv\Scripts\Activate.ps1  

---

## After Activation

Your terminal prompt usually changes to:

(venv) user@system project %

This indicates the environment is active.

---

## Deactivating the Environment

deactivate  

---

## Installing Packages Inside Virtual Environment

pip install fastapi  
pip install pydantic  
pip install requests  

Packages install only inside that environment.

---

## Requirements File

### Save Dependencies

pip freeze > requirements.txt  

### Install Later

pip install -r requirements.txt  

Used in:

- CI/CD pipelines  
- Docker builds  
- Production deployments  

---

## Best Practices

- Always create one virtual environment per project  
- Avoid installing packages globally  
- Add venv/ to .gitignore  
- Maintain a requirements.txt file  

---

# Pydantic – Data Validation Library

## Definition

Pydantic is a Python library used for:

- Data validation  
- Data parsing  
- Configuration management  

It uses Python type hints to enforce structured and validated data.

---

## Why Pydantic is Important

Common use cases:

- FastAPI development  
- AI pipelines  
- REST APIs  
- Configuration validation  
- Data engineering  

Without validation:

- Bugs  
- Security issues  
- Data corruption  

---

## Real-World Example

### API Input Example

Incoming JSON:

{
  "name": "Pranav",
  "age": "22"
}

Expected:

- Age should be an integer.

Pydantic:

- Converts automatically if possible  
- Throws validation error if invalid  

---

## Installing Pydantic

Inside a virtual environment:

pip install pydantic  

---

## Basic Pydantic Example

from pydantic import BaseModel

class User(BaseModel):
    name: str
    age: int

user = User(name="Pranav", age=22)

print(user)

---

## Explanation

- BaseModel is the core class  
- Type hints enforce validation  
- Automatic type conversion happens when possible  

---

## Validation Error Example

User(name="Pranav", age="abc")

Output:

ValidationError: value is not a valid integer

This prevents invalid data.

---

## Automatic Type Conversion Example

User(name="Pranav", age="22")

Output:

age=22

String automatically converted to integer.

---

# Advanced Pydantic Features

## Field Validation

from pydantic import BaseModel, Field

class User(BaseModel):
    name: str
    age: int = Field(gt=18)

Ensures age must be greater than 18.

---

## Custom Validators

from pydantic import BaseModel, validator

class User(BaseModel):
    name: str

    @validator("name")
    def name_not_empty(cls, v):
        if not v:
            raise ValueError("Name cannot be empty")
        return v

---

## Nested Models

from pydantic import BaseModel

class Address(BaseModel):
    city: str
    pin: int

class User(BaseModel):
    name: str
    address: Address

Used in:

- Complex APIs  
- JSON structures  
- AI workflows  

---

# Pydantic with FastAPI (Industry Usage)

from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI()

class User(BaseModel):
    name: str
    age: int

@app.post("/user")
def create_user(user: User):
    return user

Benefits:

- Automatic request validation  
- API documentation generation  
- JSON schema support  

---

# Configuration Management Using Pydantic

from pydantic import BaseSettings

class Settings(BaseSettings):
    db_url: str
    api_key: str

Reads configuration automatically from .env.

---

# Virtual Environment + Pydantic Workflow Example

Example: AI Chatbot API project.

Create environment:

python -m venv chatbot_env  

Activate:

source chatbot_env/bin/activate  

Install dependencies:

pip install fastapi pydantic uvicorn  

Benefits:

- Clean deployments  
- Dependency isolation  
- Reproducible builds  

---

# Common Mistakes

## Virtual Environment

- Not activating environment before installing packages  
- Installing packages globally  
- Committing venv folder to Git  

## Pydantic

- Ignoring validation errors  
- Overusing validators unnecessarily  
- Mixing raw dictionaries and models inconsistently  

---

# Quick Interview Answers

## What is a Virtual Environment?

An isolated Python environment used to manage project-specific dependencies without affecting global installations.

## What is Pydantic?

A Python library used for data validation, parsing, and configuration management using Python type hints.

---

# Summary

## Virtual Environment

- Dependency isolation  
- Project stability  
- Easier deployment  

## Pydantic

- Data validation  
- API development  
- Configuration management  
- Widely used in FastAPI and AI systems  

---
# Types of APIs – HTTP Methods (GET, POST, PUT, DELETE)

---

# Introduction to APIs

## What is an API?

API (Application Programming Interface) is a mechanism that allows two software systems to communicate with each other using defined rules.

In web development, APIs usually work over HTTP/HTTPS and allow:

- Data exchange between client and server  
- Integration between services  
- Automation and system interoperability  

Example:

- Mobile app fetching weather data  
- Payment gateway integration  
- AI chatbot calling backend services  

---

# HTTP Methods Overview

The most commonly used API methods are:

- GET → Retrieve data  
- POST → Create new data  
- PUT → Update existing data  
- DELETE → Remove data  

These methods follow REST architecture principles.

---

# GET API

## Definition

GET API is used to retrieve data from a server without modifying it.

It is a read-only operation.

---

## Key Characteristics

- Fetches information only  
- Does not change server data  
- Parameters sent via URL  
- Safe and idempotent  

(Idempotent means multiple identical requests produce the same result.)

---

## Example

### Request:

GET /users/101

### Response:

{
  "id": 101,
  "name": "Pranav",
  "role": "DevOps Engineer"
}

---

## Real-World Examples

- Fetch user profile  
- Load product listings  
- Retrieve analytics dashboard data  
- Fetch stock prices  

---

## Advantages

- Fast retrieval  
- Easy caching  
- Bookmarkable URLs  

---

## Limitations

- Limited data size in URL  
- Sensitive data should not be sent  

---

# POST API

## Definition

POST API is used to create new resources on the server.

It sends data in the request body.

---

## Key Characteristics

- Creates new records  
- Data sent in request body  
- Not idempotent (multiple calls create multiple records)  

---

## Example

### Request:

POST /users

Body:

{
  "name": "Pranav",
  "age": 22
}

### Response:

{
  "id": 102,
  "status": "User created"
}

---

## Real-World Examples

- User registration  
- Payment transaction submission  
- File uploads  
- Creating blog posts  

---

## Advantages

- Secure data transmission via body  
- Supports large payloads  
- Flexible structure  

---

## Common Mistakes

- Using POST for updates instead of PUT  
- Not validating input data  

---

# PUT API

## Definition

PUT API is used to update or replace an existing resource.

If the resource does not exist, some systems create it.

---

## Key Characteristics

- Updates existing resource  
- Idempotent method  
- Full resource replacement usually  

---

## Example

### Request:

PUT /users/101

Body:

{
  "name": "Pranav Kumar",
  "age": 23
}

### Response:

{
  "status": "User updated"
}

---

## Real-World Examples

- Updating user profile  
- Updating configuration settings  
- Updating inventory records  

---

## PUT vs PATCH (Important Note)

PUT:

- Full update  
- Replace entire resource  

PATCH:

- Partial update  
- Modify specific fields only  

---

# DELETE API

## Definition

DELETE API removes a specified resource from the server.

---

## Key Characteristics

- Deletes data permanently or logically  
- Idempotent operation  
- Resource identified via URL  

---

## Example

### Request:

DELETE /users/101

### Response:

{
  "status": "User deleted"
}

---

## Real-World Examples

- Delete user account  
- Remove product listing  
- Cancel subscription  
- Delete stored files  

---

## Best Practices

- Confirm deletion before execution  
- Use soft delete when needed  
- Log deletion actions  

---

# Summary Table

| Method | Purpose | Idempotent | Data Location |
|--------|--------|-----------|--------------|
| GET | Retrieve data | Yes | URL |
| POST | Create data | No | Request Body |
| PUT | Update data | Yes | Request Body |
| DELETE | Remove data | Yes | URL |

---

# Best Practices for API Design

- Use proper HTTP methods  
- Validate request data  
- Handle errors clearly  
- Use authentication  
- Document APIs properly  
- Follow REST naming conventions  

---

# Real Production API Flow Example

User Management System:

1. POST /users → Create new user  
2. GET /users/101 → Retrieve user data  
3. PUT /users/101 → Update user profile  
4. DELETE /users/101 → Delete user  

This forms a complete CRUD lifecycle:

Create → Read → Update → Delete

---

# Interview Quick Answers

## What is GET API?

Used to retrieve data from a server without modifying it.

## What is POST API?

Used to create new resources on the server.

## What is PUT API?

Used to update or replace existing resources.

## What is DELETE API?

Used to remove resources from the server.

---

# Final Takeaway

GET → Fetch data  
POST → Create data  
PUT → Update data  
DELETE → Remove data  

These four methods form the core foundation of REST API communication.

---
