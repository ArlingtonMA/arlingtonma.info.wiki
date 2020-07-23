Short term plans are to use simple enough JSON metadata for all datasets now that's easy to create by hand, but is close enough to standards that any future open data portals can consume them.

## How To Add A New Dataset

- Ensure the data is public and/or we have rights to republish it.  Anything covered by open meeting laws or that the town provides in response to a [records request](https://www.arlingtonma.gov/departments/town-manager/public-records-request-form) is certainly OK.
- Format the data into a simple CSV with rows and columns.  Understand what each column means; going forward we should work on a standard for providing keys for column names/types.
- Decide where the data belongs in an approximate functional category.  Current dir structure (propose improvements!):
  * arlingtonma.info/tree/master/docs/data
    * /demographics - population & classifications thereof, natural resources (road miles per town, square area, etc.)
    * /finance - budgets, money, salaries, expenses.
    * /governance - annual reports, org charts, structural information about town government.
    * /voting - voting data for elections, town meeting, etc.
    * _/other?_ - what other high-level categories should we use?
- If the original data source (that you downloaded from the town website, for example) is a file with rows/columns data, use the _same file name_ as that file.  Otherwise, choose a descriptive filename with extension .csv.
- Check in your _my_data_file_.csv file into the appropriate dir.
- Check in a _my_data_file_.json metadata file in the same dir using the format below.

## Notes On JSON Metadata

The JSON schema is based on [DCAT-US Schema v1.1 (Project Open Data Metadata Schema)](https://resources.data.gov/schemas/dcat-us/v1.1/) (see [sample files from US](https://resources.data.gov/schemas/dcat-us/v1.1/metadata-resources/#sample-data-files)).

Note that we're not currently doing strict JSON schema compatibility; for the time being, the .json format should be easy enough to write by hand and display using simple jekyll/liquid templates - see [_includes/dataset.html](https://github.com/ArlingtonMA/arlingtonma.info/blob/master/docs/_includes/dataset.html) et al.

See a [sample Arlington dataset .json file for population data](https://github.com/ArlingtonMA/arlingtonma.info/blob/master/docs/data/demographics/sub-est2019_25.json), and a [sample Arlington data catalog](https://github.com/ArlingtonMA/arlingtonma.info/blob/master/docs/data/governance/annual-reports.json) (collection of datasets). 

- We aren't using the additional fields the US Federal government defines (like bureauCode, programCode, etc.).
- Notes on other metadata fields:
  - Using **describedBy** and **references** are two ways to provide a pointer to human-readable pages that describe the data with greater context.
  - Use **landingPage** is another great way to point to the appropriate board/committee homepage of a document, to provide organizational context.
  - _Question:_ how should we try to use **contactPoint**?  For now, we're republishing data that is sourced to various town departments; it's not clear if it's effective for us to point end-users directly at the relevant town employee (yet), or if that would just cause confusion if site readers started emailing the town directly.
  - _TODO:_ come up with a way to assign identifiers.
  - _TODO:_ come up with taxonomy for **keyword** and **theme** metadata fields.

