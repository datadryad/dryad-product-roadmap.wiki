# Dryad–Merritt storage & replication workflow

Currently, storage and replication for Dash are managed by Merritt, and the
primary storage for most Dash deposits (with the exception of the DataONE
collection stored at New Mexico) is in an S3 bucket administered and paid
for by CDL, from which they are replicated to secondary storage (again with
the exception of New Mexico, which has no secondary storage) at SDSC.

The new UCSB Dash collection will still use the CDL S3 bucket as its
primary storage, but secondary storage will be on a UCSB-managed server
running the Merritt Cloudhost software.

Under the Dryad/Dash partnership, storage and replication will continue to
be managed by Merritt, but the primary storage for all Dash deposits will
(eventually) be in an S3 bucket administered and paid for by Dryad. Most
Dryad deposits will not be replicated to secondary storage, but where an
institution (like UCSB) is interested in providing their own secondary
storage, Merritt will be able to replicate that institution's collections
to that storage.

(Note that while UC3 has an eventual goal of ensuring that all Merritt
content has at least three replicas (one primary and two secondary), how
exactly to meet that goal is yet to be determined, and it is not reflected
here.)

## Current

1. UC collections use the UCOP S3 bucket as their primary storage, and are
   replicated to SDSC as secondary storage.
2. The DataONE collection uses a UNM-hosted Merritt Cloudhost instance as
   its primary storage, and is not replicated to any secondary storage.

[![Replication: Current](images/replication-current-1440.png)](images/replication-current-1440.png)

## UCSB rollout

1. Existing UC collections, and DataONE, will continue to use their current
   primary and secondary storage.
2. The UCSB collection will use the UCOP S3 bucket as its primary storage,
   and then be replicated to a UCSB-hosted Merritt Cloudhost instance as
   secondary storage.

[![Replication: UCSB rollout](images/replication-ucsb-rollout-1440.png)](images/replication-ucsb-rollout-1440.png)

## Dryad rollout

At the Dash/Dryad launch:

1. Dash deposits to existing collections will continue to use their current
   primary and secondary storage.
2. Existing Dryad content (and new deposits not affiliated with
   institutions that have their own collections) will use Dryad's S3 bucket
   for primary storage, with no secondary storage. (Dryad's S3 bucket is
   replicated from Amazon's West region to East, so there is at least a
   basic level of redundancy.)


[![Replication: Dryad rollout](images/replication-dryad-rollout-1440.png)](images/replication-dryad-rollout-1440.png)

## Future

Note that this is only an example; the future of replication for the UC
collections other than UCSB's has not been determined in any detail.

1. Existing Dash content in the UCOP S3 bucket and at UNM will be migrated
   to the Dryad S3 bucket.
2. Dryad's S3 storage is primary for all Dash collections.
3. On a collection-by-collection basis, Dash content can be replicated to
   other storage, e.g. UCSB's Cloudhost storage for UCSB's Dash collection,
   or SDSC for the UC Dash collections other than UCSB.

[![Replication: Future](images/replication-future-1440.png)](images/replication-future-1440.png)
