# Raw FASTQ records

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
