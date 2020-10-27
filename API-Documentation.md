- [Introduction](#introduction)
- [Schema](#schema)
- [Authentication](#authentication)
- [Endpoints](#endpoints)
  - [System](#system)
    - [[GET] Get server status](#get-get-server-status)
    - [[GET] Get a random question](https://github.com/nathanaelhoun/glowing-octo-guacamole/wiki/API-documentation#get-get-a-random-question)
    

# Introduction

The application uses the API to interact with the server.

# Schema

All API access is through HTTP(S) requests at domain.tld/api/v1. All request and response bodies are `application/json`.

# Authentication

Not required for the moment

# Endpoints

## System

### [GET] Get server status

**Endpoint**: `/api/v1/status`

**Parameters**: /

**Response format**:

```json
{
  "status": "online",
  "db_version": "2020-10-21"
}
```

### [GET] Get a random question

**Endpoint**: `/api/v1/question/:type`

**Parameters**: `type` The question type you want

**Response format**:

```json
{
 "question":
    {
      "type": 1,
      "subject": "anticonvulsivants",
      "goodAnswer": "phénytoïne",
      "badAnswers": ["aciclovir","oseltamivir","efavirenz"]
    }
}

```