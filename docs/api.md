# API

This file lists the paths of the swibit-lab API.
The paths stay stable from v1.0. The mobile client depends on them.

## Paths

Bearer means the client sends the access token in the `Authorization` header.

| Method | Path | Auth | Success status | Request body | Response |
|---|---|---|---|---|---|
| POST | `/auth/register` | none | 201 Created | email, password | the new user |
| POST | `/auth/login` | none | 200 OK | email, password | an access token |
| GET | `/tasks` | Bearer | 200 OK | none | the caller's tasks |
| POST | `/tasks` | Bearer | 201 Created | title, description, priority | the new task |
| PATCH | `/tasks/{id}` | Bearer | 200 OK | the fields to change | the updated task |
| DELETE | `/tasks/{id}` | Bearer | 204 No Content | none | none |
| POST | `/assistant/ask` | Bearer | 200 OK | question | answer and citations (v2.0) |

The statuses are the expected ones. Each one is confirmed when the path is implemented.