## Gateway to Research

### Projects

`datasets.gateway_to_research_projects()`

This dataset contains basic information about the content, year and funder of a project in Gateway to Research.

- **`project_id`** `(string)`: A URL with a unique ID for the project. The URL links to an XML representation of the project on GtR 
- **`start_year`** `(int)`: The year that the project began. Minimum value of 1975 and maximum of 2019.
- **`research_topics`** `(list of strings)`: A list of project research topics. There are 607 topics.
- **`research_subjects`** `(list of strings)`: A list of project research subjects. There are 82 subjects.
- **`abstract_texts`** `(string)`: Full text of abstract that describes the project.
- **`funder_name`** `(string)`: Acronym of funder. Includes AHRC, BBSRC, EPSRC, ESRC, MRC, NC3Rs, NERC and STFC.