The following endpoints are defined for the DD-CDN service:

#### **GET** `/<repository>/<uuid>.extension`
 - Gets the specified resource from a given repository where:
   - `<repository>` is a valid repository name (such as `attachments`)
   - `<uuid>` is the unique identifier of the file to retrieve.

Status Codes: `200` (Successful retrieval), `404` (File not found)

#### **POST** `/upload`
 - Uploads the specified resource to a repository.

Encoding type: Urlencoded `multipart/form-data`

Sample body:
```json
{
     "repository": "attachments"
}
```
Please note: The file must also be specified as part of the body, and the field must be named `file`.

Status Codes: `200` (Successful upload), `400` (Bad request)
