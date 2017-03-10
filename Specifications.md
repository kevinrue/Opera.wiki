# Database

* Raw FASTQ records (*i.e.*, either one single-end or two paired-end FASTQ files)
  - Either one or two file paths
  - Read length
  - Sequencer
  - Date of sequencing run

* Collection of experiments
  - Name
  - Count of samples (currently dummy value `0`)

* Database events
  - UserId
  - Action {create|update|delete}
  - ObjectIds
    - List to accommodate batch operations
  - Collection
    - To store in a single database events relating to all entities (*e.g.*, `RawFastqRecords`) while ensuring that the combination `ObjectIds:Collection` is unique
  - Date