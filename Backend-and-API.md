# Backend and API

This document provides detailed information about the Skittly backend infrastructure, command-line interface (CLI) tools, and RESTful APIs.

---

## Overview

The Skittly backend powers the application, providing core functionality including data handling, automated workflows, and API endpoints that integrate seamlessly with the frontend application.

---

## Technology Stack

- **Language:** Python (FastAPI framework)
- **Data storage:** SQLite, PostgreSQL (future)
- **Deployment:** GitHub Actions (CI/CD)
- **Authentication:** JWT Tokens (planned)
- **API standard:** RESTful, JSON responses

---

## Installation and Setup

To set up the Skittly backend locally:

```bash
# Clone the repository
git clone https://github.com/timedilationv2/skittly-hub.git
cd skittly-hub

# Set up virtual environment
python -m venv venv
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Run backend server
uvicorn main:app --reload
