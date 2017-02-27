:white_medium_small_square: Split React components into minimal unit components (*e.g.*, one form, one table).

* :white_check_mark: extract the table of experiments from the `App` component, and make it its own component `ExperimentsTable`
* :white_check_mark: extract the "add experiment" form from the `App` component and make it its own component `AddExperimentForm`
* :white_check_mark: extract the "remove experiment" form from the `App` component and make it its own component `RemoveExperimentForm`
* :white_medium_small_square: extract the "add raw Fastq records" form from the `RawFastqRecords` component and make it its own component.
* :white_check_mark: extract the "summary of raw Fastq records" component and make it its own component `RawFastqRecordsInfo`


:white_medium_small_square: Set up routing to separate pages:

* :white_medium_small_square: `/` : "Welcome <user/stranger>"
* :white_medium_small_square: `/rawFastq/` : count of records, paired/single, partially/unannotated, ...
* :white_medium_small_square: `/rawFastq/addBatch` : TAB-delimited text area form {filepath(s), metadata}
* :white_medium_small_square: `/rawFastq/\<id\>` : profile page where metadata can be viewed/updated
* :white_medium_small_square: `/experiments/` : name, number of samples, ...
* :white_medium_small_square: `/experiments/add` : simple text box where a new experiment can be created by name
* :white_medium_small_square: `/experiments/\<id\>` : profile page where metadata can be viewed/updated

* Make sure a navigation bar is visible at all times (*i.e.*, on all pages) at the top of the screen, including links to the various important pages, and the signin/signout form.

:white_medium_small_square: Set up event database to store all updates (*e.g.*, \<user\> added/edited \<record(s)\>)

:white_medium_small_square: Restrict users allowed to view/edit/delete records

:white_medium_small_square: Restrict ability to create accounts to admin users.

* :white_medium_small_square: : form to add accounts
* :white_medium_small_square: : users roles/permissions (*e.g.*, admin, create/edit/delete, experiments/rawFastqRecords, ...)