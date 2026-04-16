# Repository

## GitHub Repository

[FlowGate Repository](https://github.com/Trerass/FlowGate)

## Current Repository Overview

The repository contains a Django web application focused on parking congestion awareness and basic parking-related user flows for a university environment.

After the latest cleanup and refactor, the repository is organized as follows:

```text
FlowGate/
├─ flowgate/
│  ├─ settings.py
│  ├─ urls.py
│  └─ ...
├─ parqueadero/
│  ├─ models.py
│  ├─ admin.py
│  ├─ urls.py
│  ├─ views/
│  ├─ services/
│  ├─ templates/parqueadero/
│  ├─ static/parqueadero/css/
│  ├─ tests/
│  └─ migrations/
├─ manage.py
├─ requirements.txt
└─ README.md
```

## Technology Stack

- Python 3.12
- Django 5.2.11
- SQLite
- HTML/CSS

## Current Execution Instructions

### Clone the repository

```bash
git clone https://github.com/Trerass/FlowGate.git
cd FlowGate
```

### Create and activate a virtual environment

```bash
python -m venv .venv
.venv\Scripts\activate
```

### Install dependencies

```bash
pip install -r requirements.txt
```

### Apply migrations

```bash
python manage.py migrate
```

### Run the development server

```bash
python manage.py runserver
```

### Access the application

```text
http://127.0.0.1:8000/
```
