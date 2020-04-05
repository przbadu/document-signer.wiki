Document

```
document: {
  id: xxxxx,
  files: ['1.pdf', '2.pdf'],
  status: 'pending',
  senderId: user.uid,
  contacts: [{email: '', fullName: ''}, {email: '', fullName: ''}],
  subject: '',
  message: '',
}


```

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