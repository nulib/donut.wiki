### Technical overview

We've created a `CreateExifTechnicalMetadataJob` job that gets kicked off by the `CharacterizeJob` that's already present in Hyrax. 

We've included a vendored ExifTool because we need to run the tool with some extra flags to get all the Exif data that was requested. 

We're also using a new feature from Ruby 2.3 to safely/quickly access our hashes and to guard against unknown key exceptions: `hash.dig` http://ruby-doc.org/core-2.3.0_preview1/Hash.html#method-i-dig

There's a property called `exif_all_data` where we're storing the entire output hash from exif tool, so we can parse through this hash later in case we want to store additional pieces of info and we won't have to rerun the exif tool against every image. 