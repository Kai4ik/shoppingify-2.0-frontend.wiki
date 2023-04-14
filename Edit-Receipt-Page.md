## Edit Receipt Page

Users can edit receipt data - specifically merchant, purchase time & date, receipt number and each individual product (title, price, quantity, unit, total)

> Implemented using Chakra UI, react-hook-form, deep-object-diff that helps to identify changes in the object, AWS S3 (aws-sdk) to retrieve the receipt image, data fetched from PostGraphile GraphQL API using fetch & server components.

[[images/EditReceipt/Main.png]]
 
--- 

The user can cancel the receipt modification and will be redirected to the purchase history page.
The user can delete the receipt and after successful deletion will be redirected to the purchase history page.

[[images/EditReceipt/Btns.png]]

--- 

Before saving the updates, the user needs to validate the data (it makes sure, all the provided data is in the correct format and does not contradict any constraints such as product price * product  qty !=  product total or receipt subtotal + receipt  tax != receipt total)

[[images/EditReceipt/Validation.png]]

--- 

After successful validation, the user can save the updates by clicking the Save Changes button and after that, an alert will be shown notifying the user whether the receipt was successfully updated or the errors occurred and the update failed

[[images/EditReceipt/SuccessfulUpdate.png]]
