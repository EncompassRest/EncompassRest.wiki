#Reports  

##notes  
for elements that have multiple items there are 2 ways to specify which item you want.  
\[\#\] will give you the ability to specify a number for the item (Loan.applications[0] will return the element holding the primary borrower pair)  
\{*Query Parameter*\} will give you the ability to use an inline query to select the field you want. (Loan.customFields\{fieldName=\\"CX.TEST\\"\}.stringValue)  

