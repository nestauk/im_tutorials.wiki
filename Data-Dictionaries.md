This page contains information on the datasets available for Innovation Mapping tutorials. Each dataset is accompanied by a:
- short description
- code snippet to load the dataset
- breakdown of the data fields

# Data Sources
- [arXiv](#arXiv)
  - [Papers Sample](#arXiv-Papers-Sample)
  - [Articles](#arXiv-Articles)
  - [Article Categories](#arXiv-Article-Categories)
  - [Article CorEx Topics](#arXiv-Article-CorEx-Topics)
  - [Article Fields of Study](#arXiv-Article-Fields-of-Study)
  - [Article Institutes](#arXiv-Article-Institutes)
  - [Categories](#arXiv-Categories)
  - [CorEX Topics](#arXiv-CorEx-Topics)
- [CORDIS](#CORDIS)
  - [CORDIS Projects H2020 FP7 FP6](CORDIS-Projects-H2020-FP7-FP6)
  - [CORDIS Organizations H2020, FP7, FP6](#CORDIS-Organizations-H2020-FP7-FP6)
  - [CORDIS Reports H2020 FP7](#CORDIS-Reports-H2020-FP7)
- [Gateway to Research](#Gateway-to-research)
   [Gateway to Research Projects](#GtR-Projects)
- [GIS](#GIS)
  - [Country Basic Info](#Country-Basic-Info)
- [Meetup](#Meetup)
  - [Meetup Groups](#Meetup-Groups)

## arXiv

### arXiv Papers Sample

A sample dataset of 2017 papers from arXiv including the abstract and some metadata.

```python
from im_tutorials.data.arxiv import arxiv_sample_2017
arxiv_papers_df = arxiv_sample_2017()
```

- **`id`**
- **`title`**
- **`authors`**
- **`doi`**
- **`created`**
- **`abstract`**
- **`category_ids`**
- **`year_created`**

### arXiv Articles

Articles from arXiv including the title, abstract and metadata. There are 1.7 million articles, which can be loaded in chunks of 100,000 at a time.

```python
from im_tutorials.data.arxiv import arxiv_articles
arxiv_articles = arxiv_articles()

for a in arxiv_articles:
    ...
```

- **`id`** (`str`): ArXiv article ID.
- **`datestamp`**
- **`created`**
- **`updated`**
- **`title`** (`str`):
- **`journal_ref`** (`str`):
- **`doi`** (`str`):
- **`abstract`** (`str`):
- **`authors`** (`list of json`): Author list from arXiv.
- **`mag_authors`**  (`str`): Author list from Microsoft Academic Graph.
- **`mag_id`** (`list`): Microsoft Academic Graph ID.
- **`mag_match_prob`** (`float`): How well the title was matched to an article in Microsoft Academic Graph.
- **`citation_count`** (`int`): Number of citations at `citation_count_updated`.
- **`citation_count_updated`** (`datetime`): Date when citation count was last updated.
- **`msc_class`** (`str`):
- **`institute_match_attempted`** (`int`):

### arXiv Article Categories

Official arXiv categories matched to article IDs.

```python
from im_tutorials.data.arxiv import arxiv_table
arxiv_article_categories = arxiv_table('article_categories')
```

- **`article_id`** (`str`): Article ID.
- **`category_id`** (`str`): An arXiv category ID, e.g. 'hep-phys' (high energy particle physics)

### arXiv Article CorEx Topics

A set of topic modelled topics from machine learning and AI arXiv papers. Matches one or more of 27 topics to articles via their IDs along with a weight, denoting the importance of the topic for an article.

```python
from im_tutorials.data.arxiv import arxiv_table
arxiv_article_categories = arxiv_table('article_corex_topics')
```

- **`article_id`** (`str`): Article ID.
- **`topic_id`** (`str`): ID of a topic from the `arxiv_corex_topics` table.
- **`weight`** (`float`): Importance of the topic for the article.

### arXiv Article Fields of Study

Maps Microsoft Academic Graph fields of study to arXiv paper IDs.

```python
from im_tutorials.data.arxiv import arxiv_table
arxiv_article_categories = arxiv_table('article_fields_of_study')
```

- **`article_id`** (`str`): Article ID.
- **`fos_id`** (`str`): Microsoft Academic Graph field of study ID.

### arXiv Article Institutes

Maps GRID institute IDs to arXiv paper IDs.

```python
from im_tutorials.data.arxiv import arxiv_table
arxiv_article_categories = arxiv_table('article_institutes')
```

- **`article_id`** (`str`): Article ID.
- **`institute_id`** (`str`): GRID institute ID.
- **`is_multinational`** (`int`): 1 if the institute is multi-national.
- **`matching_score`** (`float`): Between 0 and 1, denoting how well the institute name was matched to GRID.

### arXiv Categories

Maps arXiv category IDs to their descriptions.

```python
from im_tutorials.data.arxiv import arxiv_table
arxiv_article_categories = arxiv_table('categories')
```

- **`id`** (`str`): Category ID. e.g. *astro-ph*
- **`description`** (`str`): Category description. e.g. *Astrophysics*

### CorEx Topics

Maps 27 machine learning and AI topic IDs to the topic terms.

```python
from im_tutorials.data.arxiv import arxiv_table
arxiv_article_categories = arxiv_table('corex_topics')
```

- **`id`** (`int`): Topic ID.
- **`description`** (`list`): Topic terms.

## CORDIS

CORDIS is the European Commission's repository that contains information on research and innovation projects funded by the EU.

### CORDIS Projects H2020 FP7 FP6

```python
from im_tutorials.data import cordis

h2020_projects_df = cordis.h2020_projects()
fp7_projects_df = cordis.fp7_projects()
fp6_projects_df = cordis.fp6_projects()
```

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

### CORDIS Organizations H2020 FP7 FP6

Each row represents an organization's involvement in a project. The organization's details are accompanied by a project ID and other information, such as the share of funding they received for that project.

```python
from im_tutorials.data import cordis

h2020_organizations_df = cordis.h2020_organizations()
fp7_organizations_df = cordis.fp7_organizations()
fp6_organizations_df = cordis.fp6_organizations()
```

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

### CORDIS Reports H2020 FP7

Progress reports for CORDIS projects. Each progress report 

```python
from im_tutorials.data import cordis

h2020_reports_df = cordis.h2020_reports()
fp7_reports_df = cordis.fp7_reports()
```

- **`rcn`** (`int`): Record number of report.
- **`language`** (`string`): Language report has been written in.
- **`title`** (`string`): Title of report.
- **`teaser`** (`string`): Truncated script of report.
- **`summary`** (`string`): Summary of project.
- **`workPerformed`** (`string`): Description of work performed.
- **`finalResults`** (`string`): Description of final project results.
- **`article`** (`string`): Text of article submitted as a report (if present, then `teaser`, `summary`, `workPerformed` and `finalResults` are null.
- **`lastUpdateDate`**: Date that report was last updated.
- **`country`** (`string`): Country from which report was submitted.
- **`projectID`** (`int`): Project ID (corresponds to `id` in the Projects table).
- **`projectAcronym`** (`string`): Project name abbreviation (corresponds to `acronym` in the CORDIS Projects table).
- **`programme`** (`string`): Code for the funding sub-programme.
- **`topics`** (`string`): Topic of the funding call.
- **`relatedFile`** (`string`): URL to accompanying file (e.g. an image). 
- **`url`** (`string`): (`string`): URL to the original report on CORDIS.

## Gateway to Research

GtR is a database of all research projects funded by UK research councils.

### GtR Projects

```python
from im_tutorials.data.gtr import gateway_to_research_projects

gtr_projects_df = gateway_to_research_projects()
```

This dataset contains basic information about the content, year and funder of a project in Gateway to Research.

- **`project_id`** `(string)`: A URL with a unique ID for the project. The URL links to an XML representation of the project on GtR 
- **`start_year`** `(int)`: The year that the project began. Minimum value of 1975 and maximum of 2019.
- **`research_topics`** `(list of strings)`: A list of project research topics. There are 607 topics.
- **`research_subjects`** `(list of strings)`: A list of project research subjects. There are 82 subjects.
- **`abstract_texts`** `(string)`: Full text of abstract that describes the project.
- **`funder_name`** `(string)`: Acronym of funder. Includes AHRC, BBSRC, EPSRC, ESRC, MRC, NC3Rs, NERC and STFC.

## GIS

Some datasets with general geographic information.

### Country Basic Info

```python
from im_tutorials.data import gis

country_df = gis.country_basic_info()
```

A table of basic information about countries.

- **`alpha2Code`** (`string`):
- **`alpha3Code`** (`string`):
- **`altSpellings`** (`list of string`):
- **`area`** (`float`):
- **`borders`** (`list of string`):
- **`callingCodes`** (`list of int`):
- **`capital`** (`string`):
- **`cioc`** (`string`):
- **`currencies`** (`list of dict`):
- **`demonym`** (`string`):
- **`flag`** (`string`):
- **`gini`** (`float`):
- **`languages`** (`list of dict`):
- **`latlng`** (`list of float`):
- **`name`** (`string`):
- **`nativeName`** (`string`):
- **`numericCode`** (`int`):
- **`population`** (`int`):
- **`region`** (`string`):
- **`regionalBlocs`** (`list of dict`):
- **`subregion`** (`string`):
- **`timezones`** (`list of string`):
- **`topLevelDomain`** (`list of string`):
- **`translations`** (`list of dict`):
- **`lat`** (`float`):
- **`lng`** (`float`):
- **`continent`** (`string`):

## Meetup

Data from [meetup.com](https://meetup.com).

### Meetup Groups

```python
from im_tutorials.data import meetup

meetup_groups_df = meetup.meetups()
```

- **`category`** (`int`):
- **`category_id`** (`int`)
- **`category_name`** (`string`):
- **`category_shortname`** (`string`):
- **`city`** (`string`):
- **`country`** (`string`):
- **`country_code`** (`string`):
- **`country_name`** (`string`):
- **`created`** (`int`):
- **`created_at`**
- **`db`** (`string`):
- **`description`** (`string`):
- **`group_name`** (`string`):
- **`id`** (`list of int`:)
- **`lang`** (`string`):
- **`lat`** (`float`):
- **`lon`** (`float`):
- **`members`** (`int`):
- **`name`** (`string`):
- **`timestamp`** (`datetime`):
- **`topics`** (`list of dict`):
- **`urlkey`** (`string`:)
- **`urlname`** (`string`):
- **`year`** (`int`):
- **`topic_names`** (`list of string`):