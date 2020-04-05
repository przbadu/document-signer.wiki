Document
- id
- files (multiple files per document)
- status
- sender (current user)
- has_many contacts
- subject
- message

Contact
- id
- email
- fullName
- color (unique color for each contact)
- role (needToSign, receiveCc)
- accessToken (unique token for each signer)


CustomField

- Name
- type (Signature, Initial, Date signed, Name, Email, Company, Title, Text, Note, Approve, Decline)
- label

SignaturePlaceholder
- custom_field_id
- 