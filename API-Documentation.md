- [Introduction](#introduction)
- [Schema](#schema)
- [Authentication](#authentication)
  - [Login](#login)
  - [Authenticated requests](#authenticated-requests)
- [Endpoints](#endpoints)
  - [System](#system)
    - [[GET] Get server status](#get-get-server-status)
    - [[GET] Get a random question](#get-get-a-random-question)
    - [[POST] Login](#post-login)
    

# Introduction

The application uses the API to interact with the server.

# Schema

All API access is through HTTP(S) requests at domain.tld/api/v1. All request and response bodies are `application/json`.

# Authentication

## Login

To connect to the application, the user must exist in the database, and provide his university password to connect via the CAS.

If all user data is correct, the API provides a token, which will be needed for future authenticated requests.

-> See [Login endpoint](https://github.com/nathanaelhoun/glowing-octo-guacamole/wiki/API-documentation#post-login).

![Login system diagram](./ressources/AuthLoginDiagram.svg)

_Diagram made with [sequencediagram.org](https://sequencediagram.org/) ([source](./ressources/AuthLoginDiagramSource.txt))._

## Authenticated requests

To send authenticated requests, you need to set the Authorization header as follows : 
```json
Authorization: Barear <token>  
```
Our client application automatically sets this header for all requests when the user is logged in.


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

### [POST] Login

**Endpoint**: `/api/v1/user/login`

**Body**: 
```json
{
  "userPseudo" : "<your ENT login>",
  "userPassword" : "<your ENT password>"
}
````

**Response format**:
```json
  {
    "pseudo" : "<your pseudo (= ENT login)>",
    "token" : "<your token>"
  }
```