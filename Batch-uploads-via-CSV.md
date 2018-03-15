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
| admin_set_id  |  | N  | N  | text (defaults if blank)  |   | 
| title  | Title  | Y (for now)  | Y  | text |  Hyrax Core Metadata  | 
| alternate_title  | Alternate Title  | Y | N | text || Image Model  | 
| call_number  | Call Number  | N | N  |   text | Image Model  |
| caption  | Caption  | N | N  |  text | Image Model  |
| catalog_key  | Catalog Key | N | N | text | Image Model |
| bibliographic_citation  | Citation | N | N | text | Hyrax Basic Metadata |
| physical_description (will change) | Physical Description | N | N || text |  Image Model 
| provenance | Provenance | N | N | text | Image Model |
| rights_holder | Rights Holder | N | N | text | Image Model |
| nul_creator | NUL Creator | N | N | text | Image Model |
| nul_contributor | NUL Contributor | N | N | text | Image Model |
| genre | Genre | N | N | URI | Image Model |
| style_period | Style Period | N | N | URI | Image Model |




