# Welcome to the CanvasReports wiki!

CanvasReports is a _Microsoft Access_ tool to create printable reports from the Instructure Canvas LMS for Account or Sub-account level reporting. We utilize downloaded CSV files from Canvas and your SIS (in our case FACT SIS) as linked tables in Access.

When downloading new CSV files from Canvas or your SIS, be sure that the Access database is closed.

Please note that all the data files in this GitHub are empty as personal data will not be shared.

## Setup
* Create a folder on your computer hard drive called C:\CanvasRoport
* Download all the files and place them into this folder.
* Download the CSV files from Canvas and your SIS and overwrite the empty files located here.

## Data Files
### grade_export.csv
This file is export from Canvas. In your account or Sub-account, go to Settings / Reports and run the Grade Export report for your term. Once the report is created, download it and save it over the current file.
### mgp_grade_export.csv
This file is export from Canvas. In your account or Sub-account, go to Settings / Reports and run the Grade Export report for your term. Once the report is created, download it and save it over the current file.
### student_export_sis.csv
This is data from your SIS. The csv needs to contain the following fields:
* **Student ID (System)** The SIS ID used in Canvas. Long Integer
* **First Name** Student First Name. Text
* **Last Name** Student Last Name. Text
* **Preferred Name** Student's preferred first name or nick name. text
* **Grade Level** The student's grade level. Integer
### athletic_rosters_sis.csv
This file is a list of the athletic roster. The file structure is the same as **student_export_sis.csv**.

