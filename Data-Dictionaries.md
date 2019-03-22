This page contains information on the datasets available for Innovation Mapping tutorials. Each dataset is accompanied by a:
- short description
- breakdown of the data fields
- code snippet to load the dataset

# Data Sources

- [CORDIS](#CORDIS)
  - [CORDIS Projects H2020 FP7 FP6](CORDIS-Projects-H2020-FP7-FP6)
  - [CORDIS Organizations H2020, FP7, FP6](#CORDIS-Organizations-H2020-FP7-FP6)
  - [CORDIS Reports H2020 FP7](#CORDIS-Reports-H2020-FP7)
- [Gateway to Research](#Gateway-to-research)
- [GIS](#GIS)
- [Meetup](#Meetup)

## CORDIS

CORDIS is the European Commission's repository that contains information on research and innovation projects funded by the EU.

#### CORDIS Projects H2020 FP7 FP6

`datasets.cordis.h2020_projects()`

`datasets.cordis.fp7_projects()`

`datasets.cordis.fp6_projects()`

- **`rcn`** (`int`): CORDIS record number.
- **`id`** (`int`): Project ID.
- **`acronym`** (`string`): Abbreviated name for the project.
- **`status`** (`string`): Indicates status of the project. Can be `SIGNED`, `TERMINATED` or `CLOSED`.
- **`programme`** (`list of string`): Code for the funding sub-programme.
- **`topics`** (`string`): Topic of the funding call.
- **`frameworkProgramme`** (`string`): High level framework programme that project has been funded by.
- **`title`** (`string`): Title of the project.
- **`startDate`** (`datetime`): Start date of the project (can be in the future).
- **`endDate`** (`datetime`): Expected end date of the project.
- **`startYear`** (`int`): Extracted from `startDate`.
- **`endYear`** (`int`): Extracted from `endDate`.
- **`projectUrl`** (`str`): URL for the project website. Doesn't exist for many projects.
- **`objective`** (`str`): Description of the projects aims and activities.
- **`totalCost`** (`float`): Total cost of the project.
- **`ecMaxContribution`** (`float`): Amount of funding contributed by the EC.
- **`call`** (`str`): The funding call answered by the project.
- **`fundingScheme`** (`str`): The type of funding scheme used by the award.
- **`coordinator`** (`str`): The lead organisation on the project.
- **`coordinatorCountry`** (`str`): The country of the lead organisation.
- **`participants`** (`list of str`): The other participating organisations.
- **`participantCountries`** (`list of str`): The countries of other participating organisations.
- **`organizations`** (`list of str`): All organisations involved in the project (coordindator + participants).
- **`countries`** (`list of str`): Countries of all organisations.

#### CORDIS Organizations H2020 FP7 FP6

Each row represents an organization's involvement in a project. The organization's details are accompanied by a project ID and other information, such as the share of funding they received for that project.

`datasets.cordis.h2020_organizations()`

`datasets.cordis.fp7_organizations()`

`datasets.cordis.fp6_organizations()`

- **`projectRcn`** (`int`): Project record number (corresponds to `rcn` in the CORDIS Projects table).
- **`projectID`** (`int`): Project ID (corresponds to `id` in the Projects table).
- **`projectAcronym`** (`string`): Project name abbreviation (corresponds to `acronym` in the CORDIS Projects table).
- **`role`** (`string`): Whether the org was a participant or coordinator.
- **`id`** (`int`): Organization's unique ID.
- **`name`** (`string`): Organization's name.
- **`shortName`** (`string`): Abbreviated name of organization.
- **`activityType`** (`string`): Activity type code (corresponds to `activityType` in the CORDIS Activity Type reference table). 
- **`endOfParticipation`** (`datetime`): Date of organization's last day of involvement on the project. 
- **`ecContribution`** (`float`): Amount of funding received by the organization for this project.
- **`country`** (`string`): Organization's main country location.
- **`street`** (`string`): Organization's main street address.
- **`city`** (`string`): Organization's main city location.
- **`postCode`** (`string`): Organization's main post code.
- **`organizationUrl`** (`string`): URL of organization.
- **`vatNumber`** (`string`): Tax number of organization.

#### CORDIS Reports H2020 FP7

Progress reports for CORDIS projects. Each progress report 

`datasets.cordis.h2020_reports()`

`datasets.cordis.fp7_reports()`

**`rcn`** (`int`): Record number of report.
**`language`** (`string`): Language report has been written in.
**`title`** (`string`): Title of report.
**`teaser`** (`string`): Truncated script of report.
**`summary`** (`string`): Summary of project.
**`workPerformed`** (`string`): Description of work performed.
**`finalResults`** (`string`): Description of final project results.
**`article`** (`string`): Text of article submitted as a report (if present, then `teaser`, `summary`, `workPerformed` and `finalResults` are null.
**`lastUpdateDate`**: Date that report was last updated.
**`country`** (`string`): Country from which report was submitted.
**`projectID`** (`int`): Project ID (corresponds to `id` in the Projects table).
**`projectAcronym`** (`string`): Project name abbreviation (corresponds to `acronym` in the CORDIS Projects table).
**`programme`** (`string`): Code for the funding sub-programme.
**`topics`** (`string`): Topic of the funding call.
**`relatedFile`** (`string`): URL to accompanying file (e.g. an image). 
**`url`** (`string`): (`string`): URL to the original report on CORDIS.

## Gateway to Research

GtR is a database of all research projects funded by UK research councils.

### Projects

`datasets.gateway_to_research_projects()`

This dataset contains basic information about the content, year and funder of a project in Gateway to Research.

- **`project_id`** `(string)`: A URL with a unique ID for the project. The URL links to an XML representation of the project on GtR 
- **`start_year`** `(int)`: The year that the project began. Minimum value of 1975 and maximum of 2019.
- **`research_topics`** `(list of strings)`: A list of project research topics. There are 607 topics.
- **`research_subjects`** `(list of strings)`: A list of project research subjects. There are 82 subjects.
- **`abstract_texts`** `(string)`: Full text of abstract that describes the project.
- **`funder_name`** `(string)`: Acronym of funder. Includes AHRC, BBSRC, EPSRC, ESRC, MRC, NC3Rs, NERC and STFC.

## GIS

### Countries Basic Information

## Meetup

### Meetup Groups