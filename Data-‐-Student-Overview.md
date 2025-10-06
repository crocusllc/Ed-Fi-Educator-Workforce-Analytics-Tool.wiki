## Student View
The Student view is used to support the EQ 3 Dashboard.  Essential Question 3 states:  *How do educator (including newly hired) counts and characteristics vary across districts/campuses?*.  In EQ 3, student data is used in just a single chart to compare Student Race/Ethnicity breakdown to staff breakdown.

### Prerequisites for ed-fi model
The core data needed to support the insights provided in the dashboard are Student, Student's association with schools and of course Student Race.  Student data should be loaded into the **edfi.Student** table.  Race information should be loaded into **edfi.StudentEducationOrganizationAssociationRace**.  Note that students with multiple races are expected to have each race loaded as a separate row into this table.  These students will be categorized as Multiracial in the view.  Student association with schools is needed for geographic breakdown and should be loaded into the **edfi.StudentSchoolAssociation** table.

Further, you must ensure that all descriptor values used by your district are loaded into the **edfi.Descriptor** table.

## Source Tables

| Table | Purpose |
| :---- | :---- |
| [edfi].[StudentSchoolAssociation]| Base table for all Student Associations |
| [edfi].[Student]| Base table for student details |
| [edfi].[School] | Used to associate Schools to districts |
| [edfi].[EducationOrganization] | Used for EdOrg Details |
| [edfi].[StudentEducationOrganizationAssociationRace] | Used to get Student Race.  A student race association should be loaded into this table for each race with which they are associated. |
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
| RaceEthnic | Race of Assigned Student | [edfi].[StudentEducationOrganizationAssociationRace] | Students with more than one race will be categorized as Multiracial |