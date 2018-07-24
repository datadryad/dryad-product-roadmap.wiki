# DSpace to Stash migration (draft)

This is a draft meant to serve as a basis for discussion. It is not a final
proposal.

Total size:

- 13 TB of S3 content
  - 9 TB public
  - 4 TB work in progress, probably mostly orphaned
- 20K public data packages
- 260K total files (incl. private files in workspaces)

## High-level migration process (path of least resistance):

1. For each Dryad package in DSpace:
   1. create `identifier` (≅ dataset) record in Stash database
      - using versionless DOI
      1. for each version in the package (**⚠️** note we might have to do
         some extra bookkeeping to make sure versions don't come through
         out of order)
         1. capture version DOIs in version record (**⚠️** add a new field
            to versions table)
         1. for each file in the Dryad package:
            1. create `upload` record in the Stash database, including:
               - file name
               - HTTP URL of file in S3
                 - temporary URLs? (might time out)
                 - permanent URLs? (access control issues)
               - size
               - mime type
               - DOI (**⚠️** not currently supported by Dash)
               - (optional:) hash algorithm & value (supported by Merritt, not
                 currently supported by Stash, maybe worth doing if we want an 
                 extra migration integrity check)
            1. for each file-level README
               - create `upload` record as above
                 - munging name to indicate which data file the README goes with
            1. convert any retained file-level metadata to appropriate
               dataset-level metadata in Stash
         1. populate other Stash database tables as necessary
            - including embargo date, if needed
            - **⚠️** including new tables needed to support new-to-Dash Dryad
              data/features
      1. For each migrated record:
         1. validate presence of all Stash-required metadata
            - **⚠️** not all Dryad packages have an abstract, so we'll need to populate
              that?
            - **⚠️** Can we do this through the Stash API without performing a
              submit? E.g. by checking for the presense of `PATCH` in the
              `Allow:` header on the `/datasets/doi` URL? Probably not currently
              supported, but should be
         1. Use Stash API to submit (`PATCH /datasets/doi` with `versionStatus`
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
      1. Receiving the package, the Merritt ingest service will (see
         Merritt [Ingest
         Process](https://github.com/CDLUC3/mrt-doc/wiki/Ingest-Process)
         docs) will:
         - create an object in the appropriate collection
         - read the manifest
         - download Dryad data files and file-level READMEs from the S3
           URLs provided in the manifest to the Ingest server (in AWS),
           assigning them the filenames provided in the manifest
           - **⚠️** authentication?
         - queue the files for storage
           - largest file ~ 400GB, shouldn't require special handling
      1. The Merritt storage service will:
         - pull the files from the Ingest server
         - characterize them with Apache Tika 
         - create a storage manifest
         - upload the files back to S3
           - need to have configured the Merritt collection to point to 
             new Dryad S3 bucket
             - match current Dryad S3 region/replication settings
         - verify the uploads
         - queue the storage manifest for inventory
      1. The Merritt inventory service will:
         - read the storage manifest
         - populate the inventory database
      1. The Stash harvester (polling every 5 minutes, or more or less
         often if we determine it's necessary) will read the new objects
         from the Merritt OAI-PMH feed
         - populate Stash Solr index
         - mark datasets as successfully submitted
1. Validate migration, however we want to do that
1. For each migrated DOI, update metadata and landing page at Datacite
   - **⚠️** The code basically exists to do this, but we'll need a script of some
     kind that can take in the list of DOIs and call that code, with access to the
     Stash database
   - **Q:** Do we want to support current `datadryad.org/resource/doi*` URLs?
     - either as the final destination, via Rails routing, or
     - as a redirect
1. For each file-level DOI, update metadata and landing page at Datacite
   - **⚠️** As above, except we'll need to cross-reference from the file-level DOIs
     in the uploads table to the corresponding dataset to get the metadata and 
1. For each version-specific DOI, update metadata and landing page at Datacite
   - pro tem: use top-level landing page
   - future: add version-specific landing pages
   - pending curator discussion
1. Launch party!
1. Delete migrated S3 files


## TBD: Antivirus tags

- Currently stored in S3 -- where should it be stored long term?

## TBD: Public vs. private

- Migrate everything?
- Migrate everything > _&lt;arbitrary date&gt;_?
- Keep old Dryad back-end running for ~ 1yr & migrate workspaces on demand?

## TBD: DataONE member node support

- use Merritt's GMN
  - need to reconfigure Merritt GMN to link to content in Merritt rather
    than replicate it physically to UNM?
- shut down Dryad's custom member node
- tell DataONE everything's been moved

   
