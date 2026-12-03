# 23 — HTTP and web fundamentals

A client sends a request; server sends a response. Requests contain method (GET/POST/PUT/PATCH/DELETE), path, headers and optional body. Responses contain status, headers and optional body, often JSON.

Common status codes: 200 OK, 201 Created, 204 No Content, 400 Bad Request, 401 Unauthorized (unauthenticated), 403 Forbidden, 404 Not Found, 422 Validation Error, 500 Server Error.

REST models resources and uses HTTP methods consistently. Authentication asks who you are; authorization asks what you may do.

**Practice:** design CRUD endpoints for tasks; choose status codes; compare GET and POST; explain auth vs permissions.

**Mini project:** write an API contract for a notes service.
