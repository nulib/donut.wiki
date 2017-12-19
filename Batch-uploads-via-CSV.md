# S3 file organization

Use the predetermined S3 bucket to upload the CSV manifest and associated files within a `/files` directory.

# Header validation

The first row of the CSV should contain headers, which are validated by `Importer::CSVParser`. Headers are validated by a combination of the Image class attributes and hard-coded values defined in the parser.

Image.attributes (as of 12/19/17):
> ["abstract", "access_control_id", "accession_number", "admin_set_id", "alternate_title", "ark", "arkivo_checksum", "based_near", "bibliographic_citation", "call_number", "caption", "catalog_key", "citation", "contributor", "contributor_role", "creator", "creator_role", "date_created", "date_modified", "date_uploaded", "depositor", "description", "embargo_id", "genre", "head", "identifier", "import_url", "keyword", "label", "language", "lease_id", "license", "on_behalf_of", "owner", "physical_description", "provenance", "proxy_depositor", "publisher", "related_url", "related_url_label", "relative_path", "representative_id", "resource_type", "rights_holder", "rights_statement", "source", "state", "style_period", "subject", "tail", "technique", "thumbnail_id", "title"]

Hard-coded headers:
> ["id", "type", "file"]
Note: `type` and `id` fields are singular, can have only one column for each

Collection headers:
> ["collection_id", "collection_title", "collection_accession_number"]

For multivalued fields, just use the same header in multiple columns, e.g. "subject", "subject", "subject" instead of "subject1", "subject2", etc.

Local authority functionality uses `*_type` pattern
=> e.g. author_type = "Person"
=>      author = "Clemens, Samuel Langhorne, 1835-1910"
We can ignore this feature import will work just fine, though it does add some complexity to the parser code.

Questions:
- Physical Description - Extent vs.
  Physical Description - Measurements?
- DATE vs. DATE CREATED?
- What is a File Label?