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

4. Before saving the receipt, the user validates the data

[[images/AddReceipt/ScannedReceipt.png]]