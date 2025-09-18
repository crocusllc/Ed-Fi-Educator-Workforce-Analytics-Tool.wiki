## Student VIEW
The Student view is used in the EQ 3 Dashboards.  Student data is used in just a single chart to compare Student Race/Ethnicity breakdown to staff breakdown.


## Prerequisites for ed-fi model
what does district need to have in place to make this work. Specific requirements.

Include decisions from Gap Review

## Source Tables

| Table | Purpose |
| :---- | :---- |
| [edfi].[StudentSchoolAssociation]| Base table for all Student Associations |
| [edfi].[Student]| Base table for student details |
| [edfi].[School] | Used to associate Schools to districts |
| [edfi].[EducationOrganization] | Used for EdOrg Details |
| [edfi].[StudentEducationOrganizationAssociationRace] | Used to get Student Race |
| [edfi].[Descriptor] | Used to get values for various descriptor codes |

## Data Elements

| Data Element | Definition | Ed-Fi Mapping | Logic/Notes |
| :---- | :---- | :---- | :---- |
| StudentID| Student unique identifier | [edfi].[Student] |  none |
| SchoolYear | School Year during which Student was associated with a School |[edfi].[StudentSchoolAssociation] Derived [EntryDate] and [ExitWithdrawDate]  | Calculated value that populates a row for each year between entry and exit dates. If entrydate month is on or after August, then associate with new school year. | 
| FirstName | Student First Name |  [edfi].[Student] |  none |
| LastName| Student Last Name |  [edfi].[Student] |  none |
| EntryDate | Date on which student was first associated with School |[edfi].[StudentSchoolAssociation] | none |
| ExitWithdrawDate | Date on which student was last associated with School |[edfi].[StudentSchoolAssociation] | none |
| Campus | Name of assigned School | [edfi].[EducationOrganization] | none|
| SchoolId | ID of assigned School | [edfi].[EducationOrganization] | none |
| District |  Name of assigned district | [edfi].[EducationOrganization] | none |
| LEAId |  Id of assigned district | [edfi].[EducationOrganization] | none |
| RaceEthnic | Race of Assigned Student | [edfi].[StudentEducationOrganizationAssociationRace] | *Need to Handle multiple races* |