# notes-api-2324802010357

## Authentication

Set `JWT_SECRET` to a strong, private value before starting the API. Register and
log in through `POST /auth/register` and `POST /auth/login`; use the returned
token as `Authorization: Bearer <token>` for every `/notes` request. Notes are
only visible and editable by the user who created them. Authentication
endpoints are limited to 20 requests per 15 minutes.