## Login page

> Implemented using Chakra UI Input, Select Components, Formik, Yup & AWS Cognito (amazon-cognito-identity-js)

Requires 2 fields from the user:
- username
- password (1 uppercase, 1 lowercase, 1 special character, 1 number, 8 characters minimum)

[[images/Login/Main.png]]

---

If the user with the given email does not exist, an error message will be shown

[[images/Login/NonExistingUser.png]]

---

If the user provided an incorrect password, an error message will be shown

[[images/Login/IncorrectPassword.png]]

