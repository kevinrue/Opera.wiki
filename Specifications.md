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

| Field | Value | Note |
| :---: | :---- | ---- |
| UserId | *String* | |
| Action | {c,u,d} (CRUD) | |
| ObjectIds | *List* | A list accommodates batch operations |
| Collection | *String* | To store in a single database events relating to all entities (*e.g.*, `RawFastqRecords`) while ensuring that the combination `ObjectIds:Collection` is unique. |
| Date | *Date* | |