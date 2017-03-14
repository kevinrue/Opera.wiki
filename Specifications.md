# Database

## Collections

### Raw FASTQ records

Either one single-end or two paired-end FASTQ files.

| Field | Value | Note |
| :---: | :---- | ---- |
| {filepath\|first} | *String* |  File path of the first (or only) mate. |
| second | *String* | File path of the second mate (paired-end records). |
| readLength | *Number* |  |
| sequencerId | *String* | Translated into sequencer name through a `Sequencers` collection. |
| dateRun | *Date* | Date of sequencing run. |

### Database events

History of events relating to the creation, edition, and deletion of records from the database.

| Field | Value | Note |
| :---: | :---- | ---- |
| userId | *String* | |
| action | {c,u,d} | From the CRUD terminology. |
| objectIds | *List* | A list accommodates batch operations |
| collection | *String* | To store in a single database events relating to all entities (*e.g.*, `RawFastqRecords`) while ensuring that the combination `ObjectIds:Collection` is unique. |
| date | *Date* | |

### Collection of experiments

This is a relatively vague concept that was used as a toy concept to develop

| Field | Value | Note |
| :---: | :---- | ---- |
| Name | *String* | |
| Count | *Number* | Count of samples (currently dummy value `0`) |

## Functionalities

### Raw FASTQ records

* Form to add a new record
  - Check validity of fields and overall form
    - New records cannot refer to files already present in the database
    - (Paired-end) first and second mates must have different file paths
    - Read length must be positive
    - Sequencer must be selected from the database
    - Date of sequencing run cannot be in the future
* Profile page for each record
  - Enable editing of meta-information (*re-uses the component above to add new records*)
* List all FASTQ records as a table
  - Link to to the profile page of each record
  - Enable filtering on meta-information
* 