# Description：
- Frontend calls this API to upload the file, and then we use the excel file to update the database using data given by the user. 

## URL: https://cmlgbackend.wdcc.co.nz/api/uploadfile

## Return: 
### Type: 
status code - 201, means created<br/>

- Notes:
  - The file key(name) should be specified as "spreadsheet"
  - Need to make sure the file has at least one row in the frontend