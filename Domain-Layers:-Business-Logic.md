The _Domain Layer_ contains **all business logic** about how to interpret the raw data that is obtained from source files and then transforming it into a coherent domain object and, finally, generating the appropriate Data Transfer Object (DTOs)  for output processing.
This module is further divided by each currently supported job type (class timetables, academic calendar, and evaluation schedule) as each of these requires specific parsing logic and object construction.

### PDF Data Extraction
PDF data extraction is done using iText and Tabula. This activity is triggered in the job’s `extractPDF` step. iText is used through the call to the extract method in the `ITextPdfExtractor` class and Tabula by invoking a custom extractor implemented through an object declaration. 
While iText output is in plain text, Tabula fetches the tables in the PDF maintaining the column and row format and returns an array of JSON objects representing a table. Each table will have the following name/value pairs:

```json
{
   "extraction_method": "lattice",
   "top": 300.81226,
   "left": 56.926014,
   "width": 479.52911376953125,
   "height": 183.77505493164062,
   "right": 536.45514,
   "bottom": 484.5873,
   "data": []
}

```

The `extraction_method` details which mode was used to retrieve the tables. Tabula allows for two approaches:
* Lattice mode is to be used if there are ruling lines each cell, as in a PDF of an Excel spreadsheet.
* Stream is the suggested mode if there are no ruling lines separating each cell.
The top, left, width, height, right, and bottom refer to the table dimensions. The last pair with the name data will be an array of with the table rows, each one an array of cells:

```json
[
   {
      "top": 300.81226,
      "left": 56.926014,
      "width": 247.92564392089844,
      "height": 15.077880859375,
      "text": "Divulgação de horários"
   },
   {
      "top": 300.81226,
      "left": 304.85165,
      "width": 231.60348510742188,
      "height": 15.077880859375,
      "text": "9 de setembro de 2020"
   }
]
```