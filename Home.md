### Schema

```json
{
  "user": {
    "id": 1,
    "email": "jane@email.com",
    "name": "Jane Doe",
    "address": "....",
    "company": {
      "name": "ABC Org",
      "address": "Xyz Street, 123",
      "logo": "/path/to/company_logo.png"
    }
  },
  "contacts": [
    {
      "id": "",
      "email": "contact@email.com",
      "name": "contact name",
      "company": "company name",
      "createdAt": "",
      "updatedAt": ""
    }
  ],
  "documents": {
    "id": "1",
    "userId": 1,
    "status": "sent",
    "subject": "NDA",
    "message": "Sign this NDA",
    "createdAt": "",
    "updatedAt": "",
    "to": [
      {
        "name": "ABC Org",
        "email": "contact@email.com"
      }
    ],
    "from": {
      "name": "",
      "email": ""
    },
    "cc": [
      {
        "name": "",
        "email": ""
      }
    ]
  },
  "uploads": [
    {
      "id": "yyy",
      "documentId": "1",
      "name": "nda.pdf",
      "extension": "pdf",
      "path": "/path/to/file",
      "createdAt": "",
      "updatedAt": ""
    }
  ],
  "recipients": {
    "signers": [
      {
        "name": "John Doe",
        "email": "john@email.com",
        "recipientId": 1,
        "placeholders": {
          "signHerePlacehlder": [
            {
              "xPosition": "150",
              "yPosition": "200",
              "uploadId": "1",
              "pageNumber": "1"
            }
          ]
        },
        "createdAt": "",
        "updatedAt": ""
      }
    ]
  }
}

```