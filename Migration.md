# DSpace to Stash migration (draft)

This is a draft meant to serve as a basis for discussion. It is not a final
proposal.

## High-level migration process (path of least resistance):

1. For each Dryad package in DSpace:
   1. create `identifier` (≅ dataset) record in Stash database
   2. for each file in the Dryad package:
      1. create `upload` record in the Stash database, including:
         - file name
         - HTTP URL of file in S3
         - size
         - mime type
         - DOI (**⚠️** not currently supported by Dash)
         - (optional:) hash algorithm & value (supported by Merritt, not
           currently supported by Stash, maybe worth doing if we want an 
           extra migration integrity check)
      2. for each file-level README
         - create `upload` record as above
           - munging name to indicate which data file the README goes with
      3. convert any retained file-level metadata to appropriate
         dataset-level metadata in Stash
   3. populate other Stash database tables as necessary
      - including embargo date, if needed
      - **⚠️** including new tables needed to support new-to-Dash Dryad
        data/features
2. For each migrated record:
   1. validate presence of all Stash-required metadata
      - **⚠️** Can we do this through the Stash API without performing a
        submit? E.g. by checking for the presense of `PATCH` in the
        `Allow:` header on the `/datasets/doi` URL? Probably not currently
        supported, but should be
   2. Use Stash API to submit (`PATCH /datasets/doi` with `versionStatus`
      `submitted`). 
      1. Using existing code, Stash will: 
         - automagically create all Stash/Merritt special metadata files (`stash-wrapper.xml`,
           `datacite.xml`, `mrt-embargo.xml`, etc.)
         - automagically create an object manifest listing:
           - the Dryad files as above, including file-level READMEs
           - the Stash/Merritt special metadata files (served by the Stash
             UI server, as now)
         - submit the package to the appropriate Merritt collection via SWORD
         - **⚠️** currently Stash also updates the DOI metadata and landing page URL at this
           point; we need to add a database flag or similar telling it **not** to do that
      2. Receiving the package, the Merritt ingest service will (see
         Merritt [Ingest
         Process](https://github.com/CDLUC3/mrt-doc/wiki/Ingest-Process)
         docs) will:
         - create an object in the appropriate collection
         - read the manifest
         - download Dryad data files and file-level READMEs from the S3
           URLs provided in the manifest to the Ingest server (in AWS),
           assigning them the filenames provided in the manifest
         - queue the files for storage
      3. The Merritt storage service will:
         - pull the files from the Ingest server
         - characterize them with Apache Tika 
         - create a storage manifest
         - upload the files back to S3
         - verify the uploads
         - queue the storage manifest for inventory
      4. The Merritt inventory service will:
         - read the storage manifest
         - populate the inventory database
      5. The Stash harvester (polling every 5 minutes, or more or less
         often if we determine it's necessary) will read the new objects
         from the Merritt OAI-PMH feed, match up the DOIs, and mark those
         datasets as successfully submitted
3. Validate migration, however we want to do that
4. For each migrated DOI, update metadata and landing page at Datacite
   - **⚠️** The code basically exists to do this, but we'll need a script of some
     kind that can take in the list of DOIs and call that code, with access to the
     Stash database
5. For each file-level DOI, update metadata and landing page at Datacite
   - **⚠️** As above, except we'll need to cross-reference from the file-level DOIs
     in the uploads table to the corresponding dataset to get the metadata and 
     landing page
6. Launch party!

       

   
