## Vacancy View
The Vacancy view feeds the EQ1 use case providing insights into all open positions for a district and county.  Essential Question 1 states:  *How do educator vacancies vary across our district/county?*

### Prerequisites for ed-fi model
The core data needed to answer this question comes form a list of vacancies loaded into the **edfi.OpenStaffPosition** table.  The view requires that an open staff position contains both a date posted and a date posting removed field.  The position closing date is needed in order to include a comprehensive depiction of historical vacancy data.  

Supplemental data, allowing for additional insights through on-dashboard filtering, include the academic subject associated each vacancy - loaded into **edfi.OpenStaffPositionAcademicSubject** and the category of the school posting the vacancy  - stored in  **edfi.SchoolCategory**.

Further, you must ensure that all descriptor values used by your district are loaded into the **edfi.Descriptor** table.

### Source Tables
| Table | Purpose |
| :---- | :---- |
| [edfi].[OpenStaffPosition] | Base table for all Vacancies |
| [edfi].[EducationOrganization] | Provides name and characteristics of school and district |
| [edfi].[School]  | Provides lookup for School-District Association |
| [edfi].[SchoolCategory] | Provides School Category (e.g. High School) |
| [edfi].[OpenStaffPositionAcademicSubject] | Provides academic subject of the associated open position |
| [edfi].[Descriptor] | Used to get values for various descriptor codes |


### Vacancy View Data Dictionary

| Data Element | Definition | Ed-Fi Mapping | Logic/Notes |
| :---- | :---- |  :---- |  :---- |
| EducationOrganizationId | EdOrd posting the vacancy, from OpenStaffPositions table | [edfi].[OpenStaffPosition] | None |
| DatePosted | Date Posted, from OpenStaffPositions table |  [edfi].[OpenStaffPosition] | None |
| DatePostingRemoved | Date on which listing was removed, from OpenStaffPositions table | [edfi].[OpenStaffPosition] | None |
| RequisitionNumber | Unique listing identifier, from OpenStaffPositions table |  [edfi].[OpenStaffPosition] |  None |
| isPositionOpen  | Flag for when a vacancy is currently open. |  [edfi].[OpenStaffPosition].RequisitionNumber | Shows requisition number when Posting removed is not null.  This allows for distinct counts when aggregating vacancies.|
| AssignmentCategory  | Category of vacancy assignment. | [edfi].[OpenStaffPositionAcademicSubject] |  None |
| AssignmentType  | Type of assignment from OpenStaffPosition table | [edfi].[OpenStaffPosition] | Using StaffClassificationDescriptorId |
| Campus  | Name of School. | [edfi].[EducationOrganization] | Field = [NameOfInstitution] |  None |
| Segment | Classification of School from SchoolCategory table | [edfi].[SchoolCategory] |  None |
| SchoolId | EdOrgId for the School | [edfi].[EducationOrganization] |  None |
| District |  Name of the District | [edfi].[EducationOrganization] | If vacancy listing is at the district level, then district name is the District name.  If the vacancy is school level, then use school name |
| LEAId |  EdOrdId of the District | [edfi].[EducationOrganization] | If vacancy listing is at the district level, then district Id.  If the vacancy is school level, then use school id |
| SchoolYear | School Year of Vacancy. | [edfi].[OpenStaffPosition]  | Format 'YYYY-YYYY' Calculated based on DatePosted, with Augutst as Cutoff month. |
| InitialSessionName | Name of the Session of DatePosted | [edfi].[OpenStaffPosition] | Assigns vacancy to one of four Seasons (Fall, Winter, Spring, Summer), hardcoded by month.  **Pending discussion of whether to use School Session instead.** |
| InitialSessionOrder | Order of the Session of DatePosted | [edfi].[OpenStaffPosition] |  Same as above, but used to define order of seasons. |
| LastRefreshed |  Most Recent Update date | [edfi].[OpenStaffPosition] | Uses Last Modified field |

