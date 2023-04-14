## Purchase History Page

Shows all purchases (receipts) made by the user (all time or specific date range). Purchases are grouped by month and can be sorted by price (low to high and reverse) and date (oldest to newest and reverse)

> Implemented using Chakra UI Accordion, Table, Select Components, data fetched from PostGraphile GraphQL API using fetch & server components.

[[images/PurchaseHistory/Main.png]]
 
--- 

Each receipt can be expanded and its details such as receipts number, merchant, date & time, subtotal, tax, total and all purchased products will be shown

[[images/PurchaseHistory/ReceiptExpand.png]]

--- 

There is an edit and delete buttons for each receipt. The edit button will redirect the user to the Edit Receipt Page and the delete button will simply delete that receipt.

[[images/PurchaseHistory/EditDeleteBtns.png]]

--- 

Receipts for each month can be sorted & filtered individually.

[[images/PurchaseHistory/IndividualReceiptFilters.png]]

--- 

Receipts can be filtered by price

[[images/PurchaseHistory/PriceFilter.png]]

--- 

Receipts can be filtered by merchants as well

[[images/PurchaseHistory/MerchantFilter.png]]
