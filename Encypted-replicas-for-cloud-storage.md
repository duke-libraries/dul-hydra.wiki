## Rationale

Duke Digital Repository will and Duke Protected Data Repository currently does store [sensitive and restricted](https://security.duke.edu/protect-your-information/data-classification-duke) data.  Duke may have legal or moral obligations to restrict storage of this data to devices physically located on campus.  In accordance with our Preservation Policy (link), we view it as absolutely vital to replicate repository content to at least 2 locations off campus and that these replicas are stored on heterogeneous architecture.  Cloud storage is the most affordable way to achieve the goals of our Preservation Policy.  We've identified [DuraCloud](http://duracloud.org/), a service of [DuraSpace Foundation](http://duraspace.org/), as the most suitable partner for this replication.  DuraCloud will manage further replication to [Amazon Glacier](https://aws.amazon.com/glacier/) initially and to [Digital Preservation Network](http://www.dpn.org/) when that becomes available.

Acknowledging that we cannot replicate protected data in the cloud as-is, we propose that we encrypt protected data locally using a commonly accepted algorithm, store the checksum of the encrypted data in the repository for later fixity comparison with the replica, and replicate the encrypted data to the cloud.  The encryption key would remain in the Protected Data Network at all times.  


## User Stories

## Functional Requirements

## Implementation Planning

Might we use something like [ruby-gpme] (https://github.com/ueno/ruby-gpgme) to encrypt with [AES-256](https://en.wikipedia.org/wiki/Advanced_Encryption_Standard), which would give us a long-trusted implementation, [GPG] (https://en.wikipedia.org/wiki/GNU_Privacy_Guard), of a trusted algorithm?  Assuming ruby-gpme is just a wrapper for GnuPG, this seems like a safe bet.