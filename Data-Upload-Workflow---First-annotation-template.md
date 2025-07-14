This Wiki describes the folder structure and data format of zip files to be uploaded in the shared [Google form](https://forms.gle/NSouyzb8VADuMyt47). As per the form, authors may submit their acoustic recordings with either **Strong** (`Type A`) or **Weak** (`Type B`) labels. 

`Type A` or Strong Labels: This is the preferred format for annotated acoustic data. This usually refers to 
1.  *Bounding box type annotations*: includes `Start time`, `End time`, `Low frequency`, `High frequency` drawn around the vocalization of an organism or event. Please refer following tutorial for annotations with Raven: [IEN-Raven-annotation-tutorial](https://docs.google.com/document/u/0/d/1p4iQ9D9blQLKgL8_gYnaJywzteBiC8GTV60MW7cWIPY/edit)
2. *Segment type annotation*: includes only start time and end time marked over the timeline of the vocalization eg. labels created through Audacity software


`Type B` or Weak Labels: You have an acoustic recording that contains the identified organism, but you are not exactly sure when in this recording that vocalization occurs or if you are unsure of the date/location of recording. For example, if you have a 1-minute recording of Gryllodes sigillatus (Tropical House Cricket), but you don’t know where in that recording it appears, this can be considered as Type B or Weak Labels.


Example zip files for the two data types along with data template, can be found in this repo's [Examples/Projects/](https://github.com/chimarkhi/bioac_annotations/tree/main/Examples/projects) path.

## Folder Structure
Primary labels and metadata information of the media is split into two different sheets of a single excel workbook, i.e. metadata and annotations. The workbook and media files should follow a file structure described below. An example of such a structure is [example_project](https://github.com/chimarkhi/bioac_annotations/tree/main/Examples/projects/example_project)
```md
my_acoustics_data
├── project_1
│   ├── audio_file_11.wav
│   ├── audio_file_12.wav
│   ├── audio_file_13.flac
│   ├── audio_file_14.mp3
│   ├── meta_annotations_proj1_01.xlsx
│   └── meta_annotations_proj1_02.xlsx
├── project_2
│   ├── audio_file_21.wav
│   ├── audio_file_22.wav
│   ├── audio_file_23.flac
│   └── audio_file_24.mp3
└───└── meta_annotations_proj2.xlsx
```
While sharing the data, it is recommended that each cloud upload be limited to less than 100Mb size. This can be done by structuring data into separate `projects` with both media and meta_annotations*.xlsx contained within it and making sure that the zipped size of a project is not greater that 100Mb. Any number of xlsx files are allowed within a project folder and each file can contain labels for any number of media files of the project. Contributors should ensure that all media files referenced by an xlsx are contained within its same folder.

## Metadata and Annotations:
This file contains all contextual information along with acoustics labels for the identified species. It's name must start with `meta` (eg. `meta_annotation20jan25.xlsx`) and data be structured according to provided downloadable [template](https://docs.google.com/spreadsheets/d/1jmd-5-1fTi4791vykwK3cSiwLKpOl3MV/edit?usp=drive_link&ouid=101383474350277382827&rtpof=true&sd=true). This file is also uploaded inside this repository's [Examples folder](https://github.com/chimarkhi/bioac_annotations/blob/main/Examples/projects/example_project/meta_annotation_template.xlsx). Each project folder should contain atleast one of such xlsx files each of which may describe any number of project's media files. 

### Meta sheet
The meta data sheet should have the following keys/columns and detailed description and guidance on filling the columns can be found in the `Guide` sheet of the template xlsx.
|Column Name 		   		| Internal Name         |Mandatory	| Description |
|---------------------------|-----------------------|-----------|-------------|
|Media File Name/Media URL	| `media_file_url`      | Yes 	 	| __unique name__ of the media file or downloadable url, if the media is uploaded on an open access platform |
|Location 					| `location`            | Yes 	 	| recording location geo-coords (latitude, longitude) eg. (40.7812, 71.2552) |
|Recording Datetime 		| `recording_datetime`  | Yes 	 	| datetime of recording in [ISO_8601](https://en.wikipedia.org/wiki/ISO_8601) format, eg. '2024-11-20T10:23:00+5:30`|
|Authors 					| `authors`				| Yes	 	| name of the contributor/data-owner|
|Data License 				| `license`           	| Yes	 	| One of the data licensing options described [here](https://indiabiodiversity.org/page/4250212) |
|Location Name 				| `location_name`       | No 	 	| free text location name |
|Recording Type				| `recording_type`      | No  	 	| PAM/focal recording |
|Channels					| `channels`         	| No  	 	| # Channels in acoustic file |
|Is Annotated? 				| `is_annotated`        | Yes	 	| Yes/No based on whether the file has accompanying acoustic annotations |
|Sampling Interval 			| `sampling_interval`   | No	 	| free text description of sampling rate (eg. 10mins every hour)|
|Recording Event Description| `event_description`   | No		| description of the recording event |
|Notes 						| `notes`               | No	 	| location/event/climate information in free text or json |

### Acoustic Annotations:
The annotations sheet contains acoustic labels identifying specific calls. 

A single file can contain information about multiple media files and should have the following keys/columns:
|Column Name 		   		| Column Name              |Mandatory| Description |
|---------------------------|--------------------------|---------|-------------|
|Media File Name/Media URL	| `media_file`             | Yes  | One of the media files from Meta sheet |
|Start Time (s)				| `start_time`         	   | Yes  | Start time of selection in seconds |
|End Time (s) 				| `end_time`        	   | Yes  | End time of selection in seconds |
|Min Frequency (kHz) 		| `min_freq`		       | No	  | Lower frequency bound of selection |
|Max Frequency (kHz) 		| `max_freq`      		   | No	  | Upper frequency bound |
|Common Name 				| `common_name`            | Yes  | List of identified species common names separated with `\|`  |
|Species ID					| `species_id`             | No   | List of identified species scientific names separated with `\|`  |
|Notes						| `Notes`                  | Yes  | Elaborate free text notes on species, behavior, call type, etc.|