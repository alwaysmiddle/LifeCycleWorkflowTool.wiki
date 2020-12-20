**Under construction**
***
### Description:

Report type operation involves no calculations compared to other types of operation. This operation stores all relevant information about report generations including areas to copy and to skip.

Report type operation consist only two set of settings from:
* Report Worksheet
> Located inside Work in progress(WIP) template.
Data source worksheet is responsible to store the data imported from the input files.
* Final Report Worksheet
> The final destination worksheet is usually located inside final template workbook.
Final destination worksheet settings guide the formatted output.



The **general operation steps** are as follows:

1. Load input files data onto the data source worksheet.
2. Input data is used for calculations on the main operation worksheet.
3. Formulas in formula row are used to process the customized calculations.
4. Output results is put on halt while waiting for copy operation into the final template.

(TODO) Link to Data source Type operation object in the class notes list.

***
### Example:

```
//JSON object for Report Type operation settings
"SummarySettings": {
      "ReportSettings": {
        "WorksheetName": "WF Summary Chart",
        "DateAddress": "N5",
        "ReadingAddress": "E1:BO118"
      },
      "FinalSettings": {
        "WorksheetName": "Summary Chart",
        "WritingAddress": "E1"
      }
    }

```
### ReportSettings
This setting give basic set of information for the program's operation. It includes the following: 

#### WorksheetName
This is the row that is designated for storing all the customized excel formula, the user could use to embed custom logic correspond to their own respective columns below the formula.

#### DateAddress
This is the row that is designated for referencing all the data source based on the main operation sheet's column name to extract data and calculate based on the logic supplied. Note that program print blank results if there are mismatching column names.

#### ReadingAddress


### FinalSettings:
Name of the worksheet in WIP template.

#### WorksheetName
This row is used as the search row to find all the column headers to operate column wise operations. If any header is missing or mismatches from the header names pre-defined in the code, the program will crush.

#### WritingAddress
This row is used as guideline for program to write its output after calculations. The end result of calculations are often 2-dimentional data tables that needs to be written to specific row. The column will be automatically matched based on the **HeaderRow** values read.
