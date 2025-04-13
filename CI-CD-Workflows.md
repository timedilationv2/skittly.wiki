# CI/CD Workflows

This document provides detailed information on Skittly's Continuous Integration and Continuous Deployment (CI/CD) processes and explores future improvements.

---

## Overview

Continuous Integration and Deployment streamline the process of releasing stable software by automating build, testing, and deployment tasks.

---

## Current CI/CD Setup

**Platform:** GitHub Actions  
**Triggers:** Automatic triggers on commits, pull requests, and merges to the main branch.

### Current Workflow:

- Run automated unit tests
- Build React frontend
- Deploy React frontend automatically to GitHub Pages
- Verify successful deployment with status badges

### Example Workflow (simplified YAML):

```yaml
name: CI-CD Pipeline

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  build-and-test:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '18.x'
      - run: npm install
      - run: npm test
      - run: npm run build

  deploy:
    needs: build-and-test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '18.x'
      - run: npm install
      - run: npm run deploy
