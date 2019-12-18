# How to Use Pyventory  

the First time you run Pyventory you will need to run Database>Update, This will add your exported information into the pyventory database.  

## Scan
### Individual (the individual scanner)  
This window is used as the primary way to Check Assets in the database. using a barcode scanner will work if programmed to read the barcode and execute enter(depending on the barcode scanner model there are ways to program a return after reading the code).  
the current display of information will include 
*Asset Tag
*Serial #
*Name
*Wired MAC
*Wireless MAC
*School# and School Name

after entering in a tag to check both pressing enter and clicking the enter button will activate the check process and clear the entry after the process is finished.

### Bulk (the Bulk Scanner)
Used to check from a list of asset tags that have been scanned into a spreadsheet.

1. select bulk under the scan menu
2. locate the file with the list of asset tags. ⚠(Must be a CSV file)⚠
3. click open and wait until the Message windows show Finished. (the process can take some time depending on how many asset tags are being checked.


## Database
the database menu holds functions that affect the database, currently both adding to and reading from the database.  
### Update
Used to update/add records to the database from a CSV file exported from Filemaker. ☠(for those that are comfortable the list that reads the columns in the CSV file is located at the top of the pyventory file and can be updated to match your CSV exported file).☠  

### Progress 
this is a Windows and it will t take a while to load depending on how many records are in your database.  
This window will show every record by the school and then by the room showing you what has been checked and what has not. 
Also when clicking on an asset number a full record will show of all known information about the record

along the right-hand side, there is a percent and numbers of records checked over what is in the school or room 
