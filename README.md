# notes-api-2324802010357

## Authentication

Set `JWT_SECRET` to a strong, private value before starting the API. Register and
log in through `POST /auth/register` and `POST /auth/login`; use the returned
token as `Authorization: Bearer <token>` for every `/notes` request. Notes are
only visible and editable by the user who created them. Authentication
endpoints are limited to 20 requests per 15 minutes.

## Tests

Run the automated tests with `npm test`. The tests use Node's built-in test
runner and do not require a database connection.

## Vercel

Import this repository into Vercel with the **Other** framework preset. Set
`MONGODB_URI`, `SUPABASE_URL`, `SUPABASE_SERVICE_KEY`, and `JWT_SECRET` in the
project's environment variables. The serverless handler in `api/index.js`
reuses the Express app and database connection; `vercel.json` routes requests
to it in the Singapore (`sin1`) region.