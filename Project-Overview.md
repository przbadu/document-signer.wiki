# Document signer

Welcome to document signer, I am creating this project to learn various technology stack
and willing to build a full feature application that allow user to:


## Features

### Sign in / Sign up

- Email, password
- Authentication using Firebase email/password authentication
- Use other authentication method as required

### Setup company

- Full Name, Company name, company size, captcha verification
- Setup user and company and register user to our app.
- One REST api e.g: `/register` should be able to setup these informations at once.

### Dashboard (Page)

- After authentication, user will see dashboard with Top Navbar (Appname, User setting, logout) and SideNavbar (Inbox, Sent, Drafts, ActionRequired, Waiting for others, Expiring Soon, Completed)
- 

### Add Document (Page)

- Full screen page (full screen modal)
- Multi-step form (Add document, Select members, Prepare signature placeholder, Review)
- **Add Document:** should display dropzone to upload PDF file
- **Select members:**
  - sender: should be the current user
  - recipients: 
    - should be able to add multiple recipients (with different roles like, signer(need to sign), cc(who will only receive the updates in email)
    - Nested fields with allow to add/remove more recipients
    - Also add these recipients in the addressbook for future use
    - Ability to choose recipient from address book, or create as new if they don't exists.
    - Fields will be (full_name, email, role)
- **Preview:** 
  - User will be presented with the preview of Pdf content in the form
  - they will see left sidebar with:
    - signature
    - initials
    - date
    - stamp
    - name
    - email
    - company name
    - title
    - In future (ability to create custom fields)
  - fields for signature like:
    - id (unique id)
    - tooltip (to describe what this field is about)
    - position (top, left) to determine, actual top and left position of the signature from current window.
- **Email:**
  - Allow user to set email header
  - Allow user to set custom email body to be sent along with attachment.

- If current user is the only signer, there should be checkbox near `Next` button which says `I am the only signer` which will then, display PDf preview, where he can add signature placeholder for himself, and sign the document rightaway.

### Create Your Signature

- ability for user to select random signatures with their name in different googlefonts
- Allow user to change their name from textbox
- Allow user to draw signature, in signature pad



**Tips:**

- If user is registered to app, and their email is used in recipient table, then they should see documents in `Inbox` tab, in left sidebar
- All documents that user sent to recipients, should be shown in Sent tab
- User can save incomplete documents, and should be shown in `Draft` tab
- If user deletes any documents, don't delete it completely, archive them and show them in archive tab

__Document status__

- draft: incomplete upload documents
- pending: completed all steps of uploads, and sent for signature, but not signed by all users
- complete: All signers have signed the document.
- Expired: Documents that passed the document signing deadline, but not signed by all signers.