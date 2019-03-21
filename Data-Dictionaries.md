This page contains information on the datasets available for Innovation Mapping tutorials. Each dataset is accompanied by a:
- short description
- breakdown of the data fields
- code snippet to load the dataset

[CORDIS](#CORDIS)

## CORDIS

CORDIS is the European Commission's repository that contains information on research and innovation projects funded by the EU.

#### Projects (H2020, FP7)

`datasets.cordis.h2020_projects()`

`datasets.cordis.fp7_projects()`

- **`rcn`** 
- **`id`** (`int`): 
- **`acronym`**
- **`status`**
- **`programme`**
- **`topics`**
- **`frameworkProgramme`**
- **`title`**
- **`startDate`**
- **`endDate`**
- **`projectUrl`**
- **`objective`**
- **`totalCost`**
- **`ecMaxContribution`**
- **`call`**
- **`fundingScheme`**
- **`coordinator`**
- **`coordinatorCountry`**
- **`participants`**
- **`participantCountries`**
- **`subjects`**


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