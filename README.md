# Inventory Management System

A lightweight Flask REST API for storing and managing inventory items in memory. The project includes automated pytest coverage and a Jenkins pipeline.

## Features

- View all inventory items
- Retrieve an item by ID
- Add a new inventory item
- Delete an existing inventory item
- Validate item names, quantities, and prices
- Run automated tests with pytest
- Health-check the running application

## Technology Stack

- Python 3
- Flask
- pytest
- Jenkins
- Git and GitHub

## Project Structure

```text
inventory-project/
├── app/
│   ├── __init__.py       # Flask application factory
│   ├── config.py         # Application configuration
│   └── inventory.py      # Inventory routes and validation
├── tests/
│   ├── test_inventory.py
│   └── test_validation.py
├── Jenkinsfile           # Jenkins CI pipeline
├── requirements.txt
└── run.py                # Application entry point
```

## Prerequisites

- Python 3.10 or later
- pip
- Optional: Jenkins for CI/CD execution

## Setup

From the project directory, create and activate a virtual environment:

**Windows**

```powers
py -m venv .venv
.venv\Scripts\activate
```

**Linux or macOS**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Install the dependencies:

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

## Run the Application

```bash
python run.py
```

The API starts on `http://localhost:5000`.

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/` | Application status |
| `GET` | `/health` | Health check |
| `GET` | `/items` | List all inventory items |
| `GET` | `/items/<id>` | Get an inventory item |
| `POST` | `/items` | Add an inventory item |
| `DELETE` | `/items/<id>` | Delete an inventory item |

### Example Requests

List items:

```bash
curl http://localhost:5000/items
```

Create an item:

```bash
curl -X POST http://localhost:5000/items ^
  -H "Content-Type: application/json" ^
  -d "{\"name\":\"Mouse\",\"quantity\":15,\"price\":500}"
```

Get an item:

```bash
curl http://localhost:5000/items/1
```

Delete an item:

```bash
curl -X DELETE http://localhost:5000/items/1
```

## Item Format

```json
{
  "name": "Mouse",
  "quantity": 15,
  "price": 500
}
```

`name` must be a non-empty string. `quantity` must be a non-negative integer. `price` must be a non-negative number.

## Run Tests

```bash
python -m pytest -v
```

To generate a Jenkins-compatible JUnit report:

```bash
python -m pytest tests --junitxml=reports/test-results.xml
```

## Jenkins

The `Jenkinsfile` provides stages for checkout, Python validation, dependency installation, health validation, automated tests, and deployment configuration. It accepts parameters for environment, version, deployment region, and whether to run tests.

## Data Storage

Inventory data is kept in memory in `app/inventory.py`. Restarting the application resets it to the initial Laptop and Keyboard items. Persistent database storage is not included.