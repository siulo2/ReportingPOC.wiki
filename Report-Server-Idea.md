# API
- POST the RDLC content (template) in: `POST /generate/rdlc?format=xxx`, xxx=PDF,EXCEL,WORD
- respond `202 Accepted` with a check code, body is a json: `{ report-id: xxxx }`, usually xxxx is a UUID.
- client later GET with the check code: `GET /report/xxxx`
- respond `202` for not ready, `200` for ready with content in body.
