# Backend & API Documentation

This page provides comprehensive documentation for the Skittly backend API, detailing endpoints, usage examples, authentication methods, and integration guidelines.

---

## Overview

The Skittly backend provides a robust, RESTful API designed to support frontend operations, CLI workflows, and integrations with third-party tools. The API enables efficient interaction between the frontend interface and backend logic, automating common tasks and managing resources such as jobs, applications, and user authentication.

---

## Base URL

All API endpoints are accessible via the following base URL:

`https://api.skittly.example.com/v1`

*(Replace `api.skittly.example.com` with your actual backend server URL)*

---

## Authentication

API requests must include a valid authentication token in the request headers. Skittly uses Bearer Token authentication for all secure endpoints.

**Example Request:**

```bash
curl -X GET "https://api.skittly.example.com/v1/jobs" \
  -H "Authorization: Bearer YOUR_API_TOKEN"
