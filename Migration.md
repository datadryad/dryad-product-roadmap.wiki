# DSpace to Stash migration

Scope:

- 13 TB of content in S3
  - 9 TB public
  - 4 TB work in progress, probably mostly orphaned
- ~20K objects
- ~260K files
  - including work in progress

**⚠️** Gotchas and new features are marked with **⚠️**. Click on each **⚠️** for more details.

## Table of contents

- [Migration process](#migration-process)
  - [Database migration](#database-migration)
  - [Validation](#validation)
  - [Submission to Merritt](#submission-to-merritt)
  - [Merritt ingest](#merritt-ingest)
  - [Harvesting](#harvesting)
  - [Validation](#validation)
  - [DOI updates](#doi-updates)
- [Additional features / work items](#additional-features--work-items)
  - [New Stash features](#new-stash-features)
    - [New database features](#new-database-features)
    - [Additional DOIs](#additional-dois)
    - [File hash algorithm &amp; value](#file-hash-algorithm--value)
    - [Antivirus tags](#antivirus-tags)
    - [Skip DOI update](#skip-doi-update)
    - [Programmatic validation](#programmatic-validation)
    - [Version submission](#version-submission)
  - [New S3 bucket](#new-s3-bucket)
- [Resolved questions](#resolved-questions)
  - [Public vs private](#public-vs-private)
- [Open questions](#open-questions)
  - [Dryad S3 URLs](#dryad-s3-urls)
  - [README name munging](#readme-name-munging)
  - [Required fields](#required-fields)
  - [DataONE member node](#dataone-member-node)
  - [Landing page URLs](#landing-page-urls)
  - [File DOI metadata](#file-doi-metadata)
  - [Version DOI metadata](#version-doi-metadata)
- [Completed](#completed)

---

## Migration process -- High-level summary

1. **Database migration:** Read the Dryad/DSpace database and create
   corresponding records in the Dryad/Stash database for each dataset,
   version, and file.
2. **Validation:** Validate the database migration.
3. **Submission to Merritt:** Use the Stash API to submit the migrated
   datasets to Merritt.
4. **Merritt ingest:** Merritt reads the data files out of the Dryad/DSpace
   S3 bucket, process them, and upload them to the new Dryad/Stash S3
   bucket.
5. **Monitoring:** Stash-notifier harvests the new records from the Merritt OAI-PMH
   field, populating the Solr database and marking the datasets as successfully
   submitted. Dash_monitor checks the datasets in Dash and marks them as successfully completed in DSpace.
6. **Statistics:** Migrate usage statistics from the old SOLR indexes into Stash.
7. **Validation:** Validate/QA the migration.
8. **DOI updates:** Update the metadata and landing page at Datacite for
   each DOI.

## Migration process -- Tasks for Completing

- clear data from dryad-migration
- migrate all archived items
- migrate all curation workflow items (from past 2 years)
- migrate all user workspace items (from past 2 years)
- add isIdenticalTo relation for the ACESSESS DOIs pointing to the equivalent Dryad DOIs
  - for 10.5061/dryad.bd157bv, add relatedIdentifier IsIdenticalTo 10.15143/C3.JEQ2013.12.0516.ds1 and 10.15143/C3.JEQ2013.12.0516.ds2
- for 10.5061/dryad.c4m181p, add relatedIdentifier IsIdenticalTo 10.15143/C3.vzj2016.10.0092.ds
- add isVersionOf field for morphobank items

## Migration process -- Details of Subprocesses

### Database migration

For each Dryad package in DSpace, create an identifier record (≅ dataset)
in the Stash database, using the "versionless" DOI for the package. 

For each version in the package, copy/convert the DSpace data into the 
appropriate fields in the Dash database. [**⚠️**](#new-database-features)

- including embargo date, if appropriate

For each file in the version, create an upload record in the Stash database,
including:

- file name
- (temporary) HTTP URL of file in S3 [**⚠️**](#dryad-s3-urls)
- size in bytes
- MIME type
- file-level DOI [**⚠️**](#additional-dois)
- antivirus tags (from S3?) [**⚠️**](#antivirus-tags)

Additionally, we should transfer any file-level metadata we want to keep
to the dataset level (or version level, properly).

For each file-level README, create an upload record as above, munging names
appropriately. [**⚠️**](#readme-name-munging)

Note that we want to be smart about which files are added (or deleted) in
which version, so we don't have any unnecessary re-downloads / re-uploads
of the same content. The file state flag on the Stash file uploads table
already supports this.

### Validation

Validate the presence of all Stash-required metadata.

- [**⚠️**](#required-fields) We may need to populate some fields that don't
  exist in Dryad.
- [**⚠️**](#programmatic-validation) We'll need a mechanism other than the
  submit page in the UI to identify validation issues.

### Statistics

[**⚠️**] Migrate usage statistics from Dryad's old SOLR indexes into Stash.

Possible approaches:
- For each data file and data package, retrieve the download and view statistics, and use the Stash API store them with the appropriate Stash dataset.
- For each entry in the SOLR index, submit it to the Stash API (or MDC) as a use, and let the appropriate filtering occur.

### Submission to Merritt

Use the Stash API to submit each version. ([**⚠️**](#version-submission)
Note that we'll need to tweak the way Stash identifies the version to be
submitted; and for each object we'll need to make sure one version is fully
processed by Merritt before submitting the next version.)

Stash will automagically create all Stash/Merritt special metadata files
(`stash-wrapper.xml`, `datacite.xml`, `mrt-embargo.xml`, etc.), as well
as an object manifest listing:

- the Dryad files as above, including file-level READMEs
- the Stash/Merritt special metadata files (served by the Stash UI server,
  as now)

Stash will submit the package to the appropriate Merritt collection via
SWORD.

Currently Stash also updates the DOI metadata and
landing page URL at this point; we need to add a database flag or similar
telling it not to do that. [**⚠️**](#skip-doi-update)

### Merritt ingest

Merritt will ingest the deposit via its ordinary [ingest
process](https://github.com/CDLUC3/mrt-doc/wiki/Ingest-Process). This consists of:

The Ingest service:

- reading the object manifest
- downloading the data files from the URLs in the manifest [**⚠️**](#dryad-s3-urls)
  (checking hashes if provided)
- posting the list of of files (also called a manifest, somewhat
  confusingly: "storage manifest") to the storage service (synchronous
  operation)
- after Storage completes, queuing the storage manifest for inventory

The Storage service:

- pulling the files from Ingest
- characterizing them with [Tika](https://tika.apache.org/)
- uploading them to S3 [**⚠️**](#new-s3-bucket), verifying the uploads

The Inventory service:

- reading the storage manifest
- populating the inventory database

Assuming we configure the appropriate collections and the appropriate storage
nodes / S3 buckets, this should require no special handling -- but see 
the [**⚠️**](#dataone-member-node) [DataONE member node](#dataone-member-node)
question below.

### Harvesting

Meanwhile, the Stash harvester has been polling Merritt's OAI-PMH feed
every five minutes. (We can tweak the frequency if needed.) As new datasets
or versions appear in the feed, the harvester will

- populate the Stash Solr index
- notify the Stash UI server that it can mark the datasets as successfully
  submitted

No new or special handling should be required here, either.

### DOI updates

For each package DOI, update the metadata and landing page at DataCite.
[**⚠️**](#landing-page-urls)

For each file-level DOI, update the landing page URL to point to the
dataset landing page, and update the metadata for the file-level DOI
to something like [**⚠️**](#file-doi-metadata) the metadata for the
package.

For each version-level DOI, likewise. [**⚠️**](#version-doi-metadata)

---

## Additional features / work items

### New Stash features

#### New database features

The Stash database schema doesn't include all the data and metadata
currently stored in Dryad/DSpace; we'll need to extend it to cover the
missing fields. We discuss here a few features that came up directly as
part of the migration, but the developers should go through the existing
data, come up with a crosswalk, and identify the gaps.

#### Additional DOIs

Stash doesn't support DOIs at the file or version level. We don't want to
generate new ones going forward, but we do want to track the existing ones
in the Stash database.

- new database fields in upload and version tables

(Note that these DOIs are just going to be additional bookkeeping metadata,
additional columns in the relevant tables; we're not going to put them in
the identifiers table or otherwise do anything with them in the short term.)

#### File hash algorithm & value

Merritt supports providing a hash algorithm and value in the manifest,
which it will use to verify downloads and uploads. The Stash manifest UI
doesn't support these (and probably shouldn't), but it would be fairly
cheap to implement on the back end and would be a good way to get more
confidence in the migration.

- add new database fields for hash algorithm & value
- on submission to Merritt, include these fields in the manifest, if
  present

#### Antivirus tags

Currently Dryad/DSpace stores antivirus scan information in S3 tags.
We don't plan to support AV scanning in the short term, but we don't
want to lose this information either. At minimum, we should record it
in the Stash database.

#### Skip DOI update

We don't want to update the DOI landing pages and metadata at DataCite
till we're confident the migration has been successful. Currently, Stash
does this right after Merritt submission; we need a flag and some code
to tell it not to, so we can do it manually later.

- "don't update this DOI" flag in database
- check for the flag before updating the DOI
- clear the flags after we (semi-manually) update all the DOIs

#### Programmatic validation

Right now (unless Scott knows different) the only way to check via the API
whether a dataset is valid for submission is to try to submit it and see if
it fails. We should consider adding another mechanism, e.g. by checking for
the presense of `PATCH` in the `Allow:` header on the `/datasets/doi` URL,
or maybe something more sophisticated, since at least during development,
till we trust the migration to make everything valid, we'll probably want
to validate without submitting.

#### Version submission

##### Stash issues

The Stash API only knows how to submit datasets, not versions, and it
assumes the existence of just one "in progress" version that needs to be
submitted. We'll need to tweak this so the API code is a little smarter
about which "resource" (≅ version) it submits, and so there's some way for
the migration script to indicate which one it should.

See:

- [StashEngine::Identifier#in_progress_resource](https://github.com/CDL-Dryad/stash/blob/v0.2.29/stash_engine/app/models/stash_engine/identifier.rb#L81-#L85)
- [StashApi::ApplicationController#set_last_resource](https://github.com/CDL-Dryad/stash/blob/v0.2.29/stash_api/app/controllers/stash_api/application_controller.rb#L38-L40)

And note that the logic there isn't quite consistent or concurrency-safe.

##### Stash → Merritt issues

Merritt doesn't support simultaneously submitting multiple versions of the
same object. We'll need to check that the previous version of each object
has been completely processed before submitting the next one, probably by
checking that it has appeared in the OAI-PMH feed, using the same hook we
currently use to update the status from 'processing' to 'published'.

### New S3 bucket

- paid for by Dryad
- same replication/region config as current S3 bucket
- for clarity/simplicity, _not_ the same as the current S3 bucket

---

## Resolved questions

### Public vs private

We will migrate all "archived" items. 

For items in curation workflow and user workspace, we will migrate everything that has been created in the past two years. A DSpace server will remain running with access to the other items, so curators can review it, and so any "missing" items can be migrated. 

## Open questions

### Dryad S3 URLs

Dryad's S3 content isn't publicly accessible (which is good). That might
mean we can't access it via HTTP, even with authentication shenanigans.
However, the way Dryad currently does downloads is by having S3 generate
24-hour temporary public URLs. We can probably use these, but we might need
to have some mechanism to keep those temporary URLs alive longer than 24
hours while we migrate.

### README name munging

We'll need to munge the names of the file-level READMEs somehow to indicate
which file they're associated with.

Worth thinking about: Merritt does support retaining a directory hierarchy
in the archive. Stash doesn't, but it might be worth looking at if that
would somehow make for a better user experience here.

### Required fields

Dryad doesn't require an abstract; Stash does. Are there any other fields
Stash requires that Dryad doesn't? What should we do about these?

### DataONE member node

Dryad has a custom DataONE member node implementation that we don't want
to support any more. Merritt has a generic DataONE member node hosted at
the University of New Mexico, used for DataONE Dash, so we should be able
to use that. However, there are some differences:

- Dryad exposes only metadata, while the Merritt GMN stores a copy of the
  data as well. The UNM storage isn't large enough to handle all the
  content in Dryad, so we'd need to modify Merritt's node to stop doing
  that, whether via the GMN's [Remote
  URL](http://dataone-python.readthedocs.io/en/latest/gmn/use-general.html#remote-url)
  feature or some other mechanism.
- It's not obvious that there's any way to "move" things from one node to
  another in the DataONE network. It's probably going to be more of a question
  of getting the new node up (or getting the new content up on the existing
  Merritt node) and then telling DataONE we're shutting down the old node.
  Or something. (Ryan will initiate a conversation with DataONE about this.)

### Landing page URLs

Currently Dash URLs are of the form:

```
https://<HOSTNAME>/stash/dataset/<DOI>
```

while Dryad URLs are of the form:

```
https://<HOSTNAME>/resource/<DOI>
```

There are advantages to continuing to support the Dryad `/resource/` URLs,
namely:

1. during the DNS switchover from the old Dryad to the new Dryad, some clients
   will still be hitting the old server
2. even though the DOI is the official permanent URL, we can be sure that the
   unofficial URLs are still out there in the wild

Whether we want `/resource/` URLs to be first-class citizens (vs. redirects to
`/stash/dataset/`), and whether if so we want to **stop** using `/stash/dataset/`
URLs, are open questions.

### File DOI metadata

We're not going to retain file-level metadata in Dryad/Stash, as such, but
we do want to keep the old file-level DOIs working and valid. Do we want to
replicate the dataset metadata for each file? Or reduce it to the minimal
author/title/abstract? Or something else? Should we mark it with `isPartOf`?

### Version DOI metadata

Likewise, we want to keep the old version-level DOIs working and valid. Do
we want to use the dataset metadata? The dataset metadata as of that
version? Author/title/abstract? Should we mark it with
`isPreviousVersionOf`? (Should we mark the last one `isIdenticalTo`,
bearing in mind that if someone does update that dataset we'd then need to
update that to `isPreviousVersionOf`? How _much_ do we care about these,
and how far do we want to go to support them?)

Currently the only version access Stash provides is access to the
individual files in each version. Should we consider adding
version-specific landing pages, which we could point these DOIs to in the
future?

### QA

How should we validate the migration? When will we know it's OK to flip the
switch and change the DNS records and update the DOIs?
