## Rationale

Duke Digital Repository will and Duke Protected Data Repository currently does store [sensitive and restricted](https://security.duke.edu/protect-your-information/data-classification-duke) data.  Duke may have legal or moral obligations to restrict storage of this data to devices physically located on campus.  In accordance with our Preservation Policy (link), we view it as absolutely vital to replicate repository content to at least 2 locations off campus and that these replicas are stored on heterogeneous architecture.  Cloud storage is the most affordable way to achieve the goals of our Preservation Policy.  We've identified [DuraCloud](http://duracloud.org/), a service of [DuraSpace Foundation](http://duraspace.org/), as the most suitable partner for this replication.  DuraCloud will manage further replication to [Amazon Glacier](https://aws.amazon.com/glacier/) initially and to [Digital Preservation Network](http://www.dpn.org/) when that becomes available.

Acknowledging that we cannot replicate protected data in the cloud as-is, we propose that we encrypt protected data locally using a commonly accepted algorithm, store the checksum of the encrypted data in the repository for later fixity comparison with the replica, and replicate the encrypted data to the cloud.  The encryption key would remain in the Protected Data Network at all times.  


## User Stories

DVS 1:DVS Collections Containing Human Subject/Sensitive Data- DVS is often asked to host/buy collection contain sensitive/restricted data for the research community at Duke.  We would like to place these in the PDN to provide authenticated access for the Duke community.

DVS 2: Data Management Sensitive and Restricted Data - DVS is often asked to consult/facilitate data management of restricted and sensitive data collections that have reached the end of the project cycle, but are required by Duke or the funder to be maintained securely at Duke for a number of years.

## Functional Requirements
* No unencrypted data must leave the PDR
* The encryption key must never leave the PDR except for:
* The encryption key must be securely stored in safe escrow somewhere outside of the PDR
* The encryption standard and tools and their implementations must be widely-accepted and in common use

## Implementation Planning

Might we use something like [ruby-gpme] (https://github.com/ueno/ruby-gpgme) to encrypt with [AES-256](https://en.wikipedia.org/wiki/Advanced_Encryption_Standard), which would give us a long-trusted implementation, [GPG] (https://en.wikipedia.org/wiki/GNU_Privacy_Guard), of a trusted algorithm?  Assuming ruby-gpme is just a wrapper for GnuPG, this seems like a safe bet.

The workflow might look something like:
1. On ingest/modification data is serialized to a bag in a staging directory
2. Checksum of encrypted bag made and stored
3. The bag is encrypted and moved to a replication directory (preventing replication of unencrypted content in event of a failure in the encryption process
4. Replication process syncs encrypted bag to remote replica site
5. Stored checksum compared to remote replica site checksum and status recorded
