## Add Receipt Page

Allows the user to upload the new receipt

> Implemented using Chakra UI, react-hook-form, data is saved to the Postgres database with the help of PostGraphile GraphQL API and receipt image is saved to AWS S3 using aws-sdk.

1. First, the user needs to upload the receipt image

[[images/AddReceipt/NoReceipt.png]]
 
--- 

2. Secondly, the user clicks the "Scan Receipt" button which makes a call to the Fast API server and gets scanned data back

[[images/AddReceipt/UploadReceipt.png]]

--- 

3. Then, the user can edit scanned data as there might be some inaccuracies. 

[[images/AddReceipt/ScannedReceipt.png]]

--- 

4. Before saving the updates, the user needs to validate the data (it makes sure, all the provided data is in the correct format and does not contradict any constraints such as product price * product qty != product total or receipt subtotal + receipt tax != receipt total)

[[images/AddReceipt/ValidationFail.png]]

[[images/AddReceipt/SuccessfulValidation.png]]