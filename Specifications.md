# Database

## Collections

* Raw FASTQ records (*i.e.*, either one single-end or two paired-end FASTQ files)

| Field | Value | Note |
| :---: | :---- | ---- |
| {filepath\|first} | *String* |  File path of the first (or only) mate. |
| second | *String* | File path of the second mate (paired-end records). |
| ReadLength | *Number* |  |
| SequencerId | *String* | Translated into sequencer name through a `Sequencers` collection. |
| DateRun | *Date* | Date of sequencing run. |

* Database events

History of events relating to the creation, edition, and deletion of records from the database.

| Field | Value | Note |
| :---: | :---- | ---- |
| UserId | *String* | |
| Action | {c,u,d} | From the CRUD terminology. |
| ObjectIds | *List* | A list accommodates batch operations |
| Collection | *String* | To store in a single database events relating to all entities (*e.g.*, `RawFastqRecords`) while ensuring that the combination `ObjectIds:Collection` is unique. |
| Date | *Date* | |

* Collection of experiments

This is a relatively vague concept that was used as a toy concept to develop

| Field | Value | Note |
| :---: | :---- | ---- |
| Name | *String* | |
| Count | {c,u,d} | Count of samples (currently dummy value `0`) |