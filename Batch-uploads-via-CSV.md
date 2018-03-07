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
 - asterisk (*) denotes multiple fields, -- these can be repeated multiple times (repeated columns) in spreadsheet

#### File Header
 - file *

#### Image Model Headers ( https://github.com/nulib/donut/blob/master/app/models/image.rb )
 - abstract * 
 - alternate_title * 
 - accession_number (required and unique)
 - call_number * 
 - caption * 
 - catalog_key * 
 - citation * 
 - physical_description *
 - provenance * 
 - rights_holder * 
 - nul_creator * 
 - nul_subject * 
 - nul_contributor * 
 - genre * (expects uri)
 - style_period * (expects (uri)
 - technique * (expects uri)

#### Administrative Metadata Headers(https://github.com/nulib/donut/blob/master/app/models/schemas/administrative.rb)
 - project_name
 - project_description 
 - proposer
 - project_manager
 - task_number
 - preservation_level (Expecting values: 1, 2, or 3)
 - project_cycle
 - status

### Workflow Metadata (https://github.com/nulib/donut/blob/master/app/models/schemas/workflow.rb)
 - abstract
 - box_name
 - box_number
 - folder_name
 - folder_number

#### Hyrax Basic Metadata Headers (https://github.com/samvera/hyrax/blob/master/app/models/concerns/hyrax/basic_metadata.rb)
 - resource_type *  
   - (value should be 'id' from here: https://github.com/nulib/donut/blob/master/config/authorities/resource_types.yml)     
 - creator *  
 - contributor *  
 - description *  
 - keyword *  
 - license *  
   - value should be 'id' from here: https://github.com/nulib/donut/blob/master/config/authorities/licenses.yml
 - rights_statement *  
   - value should be 'id' from: https://github.com/nulib/donut/blob/master/config/authorities/rights_statements.yml
 - publisher *  
 - date_created *  
 - subject *  
 - language *  (expects uri)
 - identifier *  
 - based_near *  (expects uri)
 - related_url *  
 - bibliographic_citation *  
 - source *  

#### Hyrax Core Metadata Headers (https://github.com/samvera/hyrax/blob/master/app/models/concerns/hyrax/core_metadata.rb)
 - title * 

#### Other Headers
* id (leave blank for new records)
* type (Model type, i.e. Image)

#### Collection headers:
* collection_id 
* collection_title (if no collection_id, a new collection will be created with this name)
* collection_accession_number (not implemented in Donut)
* admin_set_id

#### Local authority functionality uses `*_type` pattern (not implemented in Donut)
=> e.g. author_type = "Person"
=>      author = "Clemens, Samuel Langhorne, 1835-1910"
We can ignore this feature import will work just fine, though it does add some complexity to the parser code.

