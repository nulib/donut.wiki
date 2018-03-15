## S3 file organization

Use the predetermined S3 bucket to upload the CSV manifest and associated files within subdirectories.

## General Guidelines
 - Each row of the spreadsheet represents one Image (Work)
 - Each work can have multiple files (FileSets) attached. 
   - List each additional file in a separate column (with the 'file' header)
   - file paths should be relative to the .csv file in the S3 bucket. So if there is a file named 'nul.jpg' inside a folder named 'files', you would list 'files/nul.jpg' in the spreadsheet
 - Links to where the metadata is defined are given, if this code changes, the headings in this wiki page may become outdated. 

### Sample Spreadsheet
The spreadsheet should follow this general format:
https://github.com/nulib/donut/blob/master/spec/fixtures/csv/sample.csv

## Header validation

The first row of the CSV should contain headers, which are validated by `Importer::CSVParser`. Headers are validated by a combination of the Image class and base Hyrax attributes and hard-coded values defined in the parser. For multivalued fields, just use the same header in multiple columns, e.g. "subject", "subject", "subject" instead of "subject1", "subject2", etc.

## Headers to use
 - Include headers in the first row of the spreadsheet. Available heading names to use are listed below. 
 - Multi-valued properties can be repeated multiple times (repeat columns in spreadsheet)


| Header to Use for Batch  | Label in Hyrax UI | Multi-valued (repeatable) | Required? | Content Expected | defined in |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | 
| accession_number  | Accession Number  | N  | Y  | text  | Image Model  | 
| title  | Title  | Y (for now)  | Y  | Hyrax Core Metadata  |  text |
| alternate_title  | Alternate Title  | Y | N  | Image Model  |  text |
| call_number  | Call Number  | N | N  | Image Model  |  text |
| caption  | Caption  | N | N  | Image Model  |  text |
| catalog_key  | Catalog Key | N | N | Image Model | text |
| bibliographic_citation  | Citation | N | N | Hyrax Basic Metadata | text |
| physical_description (will change)  | Physical Description | N | N | Image Model | text |
| provenance | Provenance | N | N | Image Model | text |
| rights_holder | Rights Holder | N | N | Image Model | text |
| nul_creator | NUL Creator | N | N | Image Model | text |
| nul_contributor | NUL Contributor | N | N | Image Model | text |
| genre | Genre | N | N | Image Model | URI |
| style_period | Style Period | N | N | Image Model | URI |




