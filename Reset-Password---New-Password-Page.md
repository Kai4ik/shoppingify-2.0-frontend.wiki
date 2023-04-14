## Reset Password - New Password Page

The reset password process steps:
1. Verification code is requested
2. User enters the verification code that was sent to the email and a new password

> Implemented using Chakra UI Input, Select Components, Formik, Yup & AWS Cognito (amazon-cognito-identity-js)

Requires 2 fields from the user:
- verification code
- new password (the password needs to be a minimum of 8 characters in length and contain at least 1 uppercase character, 1 lowercase character, 1 special character & 1 number.)

[[images/ResetPassword/Main.png]]


