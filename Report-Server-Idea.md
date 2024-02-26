# API

## create RDLC template
  - `POST /rdlc`, content-type is `text/xml`, body is the RDLC content.
  - on success, respond `201 Created`, url returned in `Location:` header, e.g. `Location: /report/982`. (usually a UUID)
  - respond other HTTP codes for other cases.

## render report
- `GET /report?id=x&format=f`
  - `id`: the rdlc id returned from RDLC creation.
  - `format`: `pdf` | `excel` | `word`

## others
- async
  - respond `202 Accepted` with a check code, body is a json: `{ report-id: xxxx }`, usually xxxx is a UUID.
  - client later GET with the check code: `GET /report/xxxx`
  - respond `202` for not ready, `200` for ready with content in body.
- sync
  - respond `200 OK` with report binary stream in content.

