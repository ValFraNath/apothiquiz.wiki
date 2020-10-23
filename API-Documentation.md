# API Documentation

- [API Documentation](#api-documentation)
  - [Introduction](#introduction)
  - [Schema](#schema)
  - [Authentication](#authentication)
  - [Endpoints](#endpoints)
    - [System](#system)
      - [[GET] Get server status](#get-get-server-status)

## Introduction

The application uses the API to interact with the server.

## Schema

All API access is through HTTP(S) requests at domain.tld/api/v1. All request and response bodies are `application/json`.

## Authentication

Not required for the moment

## Endpoints

### System

#### [GET] Get server status

**Endpoint**: `/api/v1/status`

**Parameters**: /

**Response format**:

```json
{
  "status": "online",
  "db_version": "2020-10-21"
}
```
