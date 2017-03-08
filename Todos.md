:white_medium_small_square: Validate database-related fields
* :white_medium_small_square: Check that the sequencer is in the database
* :white_medium_small_square: Check that file path are not in the database

:white_medium_small_square: Re-use the components `RawFastqRecordPaired` and `RawFastqRecordSingle` both to display information of an existing record and to add a new one.

:white_check_mark: Split React components into minimal unit components (*e.g.*, one form, one table).

* :white_check_mark: extract the table of experiments from the `App` component, and make it its own component `ExperimentsTable`
* :white_check_mark: extract the "add experiment" form from the `App` component and make it its own component `AddExperimentForm`
* :white_check_mark: extract the "remove experiment" form from the `App` component and make it its own component `RemoveExperimentForm`
* :white_check_mark: extract the "add raw Fastq records" form from the `RawFastqRecords` component and make it its own component.
* :white_check_mark: extract the "summary of raw Fastq records" component and make it its own component `RawFastqRecordsInfo`


:white_check_mark: Set up routing to separate pages:

* :white_check_mark: `/` : "Welcome <user/stranger>"
* :white_check_mark: `/rawFastq/` : count of records, paired/single, partially/unannotated, ...
* :white_check_mark: `/rawFastq/add` : TAB-delimited text area form {filepath(s), metadata}
* :white_check_mark: `/rawFastq/:id` : profile page where metadata can be viewed/updated
* :white_check_mark: `/experiments/` : name, number of samples, ...
* :white_check_mark: `/experiments/add` : simple text box where a new experiment can be created by name
* :white_check_mark: `/experiments/remove` : simple text box where a new experiment can be created by name
* :x: `/experiments/:id` : profile page where metadata can be viewed/updated
  - Experiments are a high-level entity that will be redesigned appropriately only after lower-level entities are consolidated. Other experiment pages listed above are currently kept for demonstration purpose only.

:white_check_mark: Make sure a navigation bar is visible at all times (*i.e.*, on all pages) at the top of the screen, including links to the various important pages, and the signin/signout form.

:white_check_mark: Ensure subscription is ready before submitting query. Currently, 'undefined' is given as props because query is submitted before the subscription is ready. This result in misleading messages (record not found) and errors when trying to access fields before the object is actually returned.

:white_check_mark: Create a profile page/form for each raw FASTQ record
* :white_check_mark: single-end
* :white_check_mark: paired-end

:white_medium_small_square: Set up event database to store all updates (*e.g.*, \<user\> added/edited \<record(s)\>)

:white_medium_small_square: Restrict users allowed to view/edit/delete records

:white_medium_small_square: Restrict ability to create accounts to admin users.

* :white_medium_small_square: : form to add accounts
* :white_medium_small_square: : users roles/permissions (*e.g.*, admin, create/edit/delete, experiments/rawFastqRecords, ...)