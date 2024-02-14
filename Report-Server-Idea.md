# API
- submit RDLC template first:
  - `POST /rdlc`, content-type is `text/xml`, body is the RDLC content.
  - on success, respond `201 Created`, url returned in `Location:` header, e.g. `Location: /report/982`. (usually a UUID)
  - respond other HTTP codes for other cases.
- to generate:
  - no parameter, use `GET`: `GET /report/xxx?format=xxx` (the URI returned in RDLC submission), where fff=`pdf`|`excel`|`word`
  - with parameters, use `POST /report/xxx?format=xxx`, body is a JSON with parameters such as:
    ```json
    { 
      "parameters":
      [{"name": "start_date", "value": "2020-08-20", "type": "date"},
       {"name": "end_date", "value": "2020-12-20", "type": "date"},
       {"name": "return_count", "value": "80", "type": "number"}]
    }
    ```
- async
  - respond `202 Accepted` with a check code, body is a json: `{ report-id: xxxx }`, usually xxxx is a UUID.
  - client later GET with the check code: `GET /report/xxxx`
  - respond `202` for not ready, `200` for ready with content in body.
- sync
  - respond `200 OK` with report binary stream in content.

