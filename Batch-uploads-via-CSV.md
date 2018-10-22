## General Guidelines
 - Each row of the spreadsheet will create one Image (Work)
 - Each work can have multiple files (FileSets) attached.
   - List each additional file in a separate column (with the 'file' header)
   - The .csv manifest file for the batch should be uploaded to appropriate s3 dropbox. The batch will kick off as soon as the .csv is uploaded to the bucket so you'll want to do this after the image files are in place.
   - image file paths should be relative to where the .csv file is located .
     - Example: If .csv file is in the root of the bucket and the file: 'nul.jpg' inside a folder named 'files', you would list 'files/nul.jpg' in the spreadsheet for 'file'.
     - Example: If the .csv file and a file: 'nul.jpg' are both inside a directory named 'files', you would list 'nul.jpg' in the spreadsheet for 'file'.
 - Links to where the metadata is defined are given, if this code changes, the headings in this wiki page may become outdated.

## S3 file organization

Use the predetermined S3 bucket to upload the .csv manifest and associated files within subdirectories.
 -- `stack-s-donut-batch` or `stack-p-donut-batch`

## Sample Spreadsheet
The spreadsheet should follow this general format:
https://github.com/nulib/donut/blob/master/spec/fixtures/csv/sample.csv

## Header validation

The first row of the .csv should contain headers, which are validated. Headers are validated by a combination of the Image class and base Hyrax attributes and hard-coded values defined in the parser. For multivalued fields, just use the same header in multiple columns, e.g. "subject", "subject", "subject" instead of "subject1", "subject2", etc.

## Depositor (optional)
* email of the depositor may optionally be included as the first line of the spreadsheet, right before the header row. If none is provided, depositor will default to the first user stored in the Hyrax database.

## Collections and Admin Sets
* Works must belong to one (and only one) Admin Set. If `admin_set_id` is not provided, works will default into Default Admin Set (? confirm)
* Works do not need to be in a collection and may belong to more than one collection (depending on collection type)
* If `collection_id` of an existing collection is provided works will belong to that collection
* If the collection does not exist a new User collection will be created with the `collection_name`

## Visibility (optional)
The three options available for the `visibility` header are:
* `open`
* `authenticated`
* `restricted`

Open corresponds to `public`, `authenticated` means people logged in with a NU netid can access them, and `restricted` means private in Donut, which is also the default value

The `visibility` header does *not* need to be included in the spreadsheet.
`restricted` is the default value if nothing is provided

## Source of Headers
Headers in the table below may become outdated if Model properties are updated.
* [Hyrax Core Metadata](https://github.com/samvera/hyrax/blob/master/app/models/concerns/hyrax/core_metadata.rb)
* [Hyrax Basic Metadata](https://github.com/samvera/hyrax/blob/master/app/models/concerns/hyrax/basic_metadata.rb)
* [Donut Image Model](https://github.com/nulib/donut/blob/master/app/models/image.rb)
* [Donut Administrative Metadata](https://github.com/nulib/donut/blob/master/app/models/schemas/administrative.rb)
* [Donut Common Metadata](https://github.com/nulib/donut/blob/master/app/models/schemas/common_metadata.rb)
* [Donut Workflow Metadata](https://github.com/nulib/donut/blob/master/app/models/schemas/workflow.rb)
* [Hydra Access Controls](https://github.com/samvera/hydra-head/blob/master/hydra-access-controls/app/models/concerns/hydra/access_controls/access_right.rb)

## Headers to use
 - Include headers in the first row of the spreadsheet. Available heading names to use are listed below.
 - Multi-valued properties can be repeated multiple times (repeat columns in spreadsheet)

| Header to Use for Batch  | Label in Hyrax UI | Multi-valued (repeatable) | Required? | Content Expected | defined in |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| **accession_number**  | Accession Number  | Y  | Yes (and unique)  | text  | Donut Image Model  |
| **type**  | Work (Model) Type  | N  | Yes  | Image  |   |
| **title**  | Title  | Y (single value intended)  | Yes  | text |  Hyrax Core Metadata  |
| **admin_set_id**  |  | N?  | N  | text (defaults if blank)  |   | 
| **collection_id**  |  | ?  | N  | text (id of existing collection)  |   |
| **collection_title**  |  | ?  | N  | text (name of new collection to create)  |   |
| **file**  |  | Y  | Yes  | text (path to file(s) from bucket root  |   |
| abstract  | Abstract or Summary  | Y | N | text | Donut Workflow  |
| alternate_title  | Alternate Title  | Y | N | text | Donut Image Model  |
| based_near  | Location (Place of Publication) | Y | N | URI | Hyrax Basic Metadata |
| bibliographic_citation  | Citation | Y | N | text | Hyrax Basic Metadata |
| box_name  | Box Name | Y | N | text | Donut Workflow |
| box_number  | Box Number | Y | N | text | Donut Workflow |
| call_number  | Call Number  | N | N  |   text | Donut Image Model  |
| caption  | Caption  | Y | N  |  text | Donut Image Model  |
| catalog_key  | Catalog Key | Y | N | text | Donut Image Model |
| creator  | Creator  | Y | N  | URI | Hyrax Basic Metadata  |
| contributor  | Contributor  | Y | N  | URI | Hyrax Basic Metadata  |
| date_created  | Date Created  | Y | Yes  |  text (EDTF date) | Hyrax Basic Metadata  |
| description  | Description  | Y | N  |  text  | Hyrax Basic Metadata  |
| folder_name  | Folder Name  | Y | N  |  text  | Donut Workflow  |
| folder_number  | Folder Number  | Y | N  |  text  | Donut Workflow  |
| genre | Genre | Y | N | URI | Image Model |
| identifier | Identifier | Y | N | text | Hyrax Basic Metadata |
| keyword | Keyword | Y | N | text | Hyrax Basic Metadata |
| language | Language | Y | N | URI | Hyrax Basic Metadata |
| license | License | Y | N | text - value should be 'id' from [here](https://github.com/nulib/donut/blob/master/config/authorities/licenses.yml) | Hyrax Basic Metadata |
| notes | Notes | Y | N | text | Donut Image Model |
| nul_contributor | NUL Contributor | Y | N | text | Donut Image Model |
| nul_creator | NUL Creator | Y | N | text | Donut Image Model |
| nul_use_statement | NUL Use Statement | Y | N | text | Donut Common Metadata |
| physical_description material | Physical Description Material | Y | N | text |  Donut Image Model
| physical_description size | Physical Description Size | Y | N | text |  Donut Image Model
| preservation_level  | Task Number | N | Yes | text - value (id) from: https://github.com/nulib/donut/tree/master/config/authorities/preservation_level.yml | Donut Admin Metadata |
| project_cycle  | Project Cycle  | Y | N | text |  Donut Admin Metadata |
| project_description  | Project Description  | Y | N | text |  Donut Admin Metadata  |
| project_manager  | Project Manager  | Y | N | text |  Donut Admin Metadata |
| project_name  | Project Name  | Y | N | text |  Donut Admin Metadata |
| proposer  | Proposer  | Y | N | text |  Donut Admin Metadata |
| provenance | Provenance | Y | N | text | Donut Image Model |
| publisher | Publisher | Y | N | text | Hyrax Basic Metadata |
| related_material | Related Material | Y | N | text | Donut Image Model |
| related_url | Related URL | Y | N | text | Hyrax Basic Metadata |
| resource_type | Resource Type | Y | N | text - value should be (id) from [here](https://github.com/nulib/donut/blob/master/config/authorities/resource_types.yml)  | Hyrax Basic Metadata |
| rights_statement | Rights Statement | Y (but only expecting one) | Yes | text - value should be (id) from [here](https://github.com/nulib/donut/blob/master/config/authorities/rights_statements.yml)  | Hyrax Basic Metadata |
| rights_holder | Rights Holder | Y | N | text | Donut Image Model |
| scope_and_contents | Scope and Contents | Y | N | text | Donut Image Model |
| series | Archival Series | Y | N | text | Donut Image Model |
| source  | Source | Y | N | text |  Hyrax Basic Metadata |
| status  | Status | n | Yes | text - values (id) from: https://github.com/nulib/donut/tree/master/config/authorities/status.yml |  Donut Admin Metadata |
| style_period | Style Period | Y | N | URI | Donut Image Model |
| subject | NUL Subject | Y | N | text | Hyrax Basic Metadata |
| subject_geographical | Subject (Geographical) | Y | N | URI | Donut Image Model |
| subject_temporal | Subject (Temporal) | Y | N | text | Donut Image Model |
| subject_topical | Subject (Topical) | Y | N | URI | Donut Image Model |
| table_of_contents | Table of Contents | Y | N | URI | Donut Image Model |
| technique | Technique | Y | N | URI | Donut Image Model |
| task_number  | Task Number | Y | N | text |  Donut Admin Metadata |
| visibility | Visibility | N | N | open, authenticated, or restricted | Hydra Access Controls |
| architect | Architect | Y | N | URI | Donut Common Metadata |
| artist | Artist | Y | N | URI | Donut Common Metadata |
| author | Author | Y | N | URI | Donut Common Metadata |
| cartographer | Cartographer | Y | N | URI | Donut Common Metadata |
| collector | Collector | Y | N | URI | Donut Common Metadata |
| compiler | Compiler | Y | N | URI | Donut Common Metadata |
| composer | Composer | Y | N | URI | Donut Common Metadata |
| designer | Designer | Y | N | URI | Donut Common Metadata |
| director | Director | Y | N | URI | Donut Common Metadata |
| distributor | Distrubutor | Y | N | URI | Donut Common Metadata |
| donor | Donor | Y | N | URI | Donut Common Metadata |
| draftsman | Draftsman | Y | N | URI | Donut Common Metadata |
| editor | Editor | Y | N | URI | Donut Common Metadata |
| engraver | Engraver | Y | N | URI | Donut Common Metadata |
| illustrator | Illustrator | Y | N | URI | Donut Common Metadata |
| librettist | Librettist | Y | N | URI | Donut Common Metadata |
| musician | Musician | Y | N | URI | Donut Common Metadata |
| performer | Performer | Y | N | URI | Donut Common Metadata |
| photographer | Photographer | Y | N | URI | Donut Common Metadata |
| presenter | Presenter | Y | N | URI | Donut Common Metadata |
| printer | Printer | Y | N | URI | Donut Common Metadata |
| printmaker | Printmaker | Y | N | URI | Donut Common Metadata |
| producer | Producer | Y | N | URI | Donut Common Metadata |
| production_manager | Production Manager | Y | N | URI | Donut Common Metadata |
| screenwriter | Screenwriter | Y | N | URI | Donut Common Metadata |
| sculptor | Sculptor | Y | N | URI | Donut Common Metadata |
| sponsor | Sponsor | Y | N | URI | Donut Common Metadata |
| transcriber | Transcriber | Y | N | URI | Donut Common Metadata |
