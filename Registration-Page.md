## Registration page

> Implemented using Chakra UI Input, Select Components, Formik, Yup & AWS Cognito (amazon-cognito-identity-js)

Requires 6 fields from the user:
- username
- password (1 uppercase, 1 lowercase, 1 special character, 1 number, 8 characters minimum)
- First Name
- Last Name
- Gender 
- Birth Date

[[images/Registration/Main.png]]

---

All fields are required and error messages will be shown if any of them will be missing

[[images/Registration/RequiredFields.png]]

---

Password needs to be a minimum of 8 characters in length and contain at least 1 uppercase character, 1 lowercase character, 1 special character & 1 number.

[[images/Registration/PasswordError.png]]

---

If a user with such an email exists, the user will be notified 

[[images/Registration/ExistingError.png]]
