Dashboards developed for the Workforce Analytics Tool are supported by several views built on top of an Ed-Fi data store.
* [Edfi_EW_VW_Vacancy.sql](https://github.com/crocusllc/Ed-Fi-Educator-Workforce-Analytics-Tool/blob/main/views/Edfi_EW_VW_Vacancy.sql)
* [Edfi_EW_VW_Staff.sql](https://github.com/crocusllc/Ed-Fi-Educator-Workforce-Analytics-Tool/blob/main/views/Edfi_EW_VW_Staff.sql)
* [Edfi_EW_VW_Student.sql](https://github.com/crocusllc/Ed-Fi-Educator-Workforce-Analytics-Tool/blob/main/views/Edfi_EW_VW_Student.sql)
* [Edfi_EW_VW_StudentStaff_Ethnic.sql](https://github.com/crocusllc/Ed-Fi-Educator-Workforce-Analytics-Tool/blob/main/views/Edfi_EW_VW_StudentStaff_Ethnic.sql)

Each view is designed to supply required data to the dashboard with minimal additional PowerBI manipulation.  Because dashboards require time-series data to show trends over time, single Vacany and Staff records containing begin and end dates are transformed, using recursive SQL, into annual data sets.

## VACANCY VIEW
The Vacancy view feeds the EQ1 use case providing insights into all open positions for a District and county.

### Source Tables
| Table | Purpose |
| :---- | :---- |
| edfi.OpenStaffPosition | Base table for all Vacancies |
| edfi.EducationOrganization | Provides name and characteristics of school and district |
| edfi.School  | Provides lookup for School-District Association |
| edfi.SchoolCategory | Provides School Category (e.g. High School) |
| edfi.OpenStaffPositionAcademicSubject | Provides academic subject of the associated open position |
| edfi.Descriptor | Used to get values for various descriptor codes |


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


## STAFF VIEW
The Staff view feeds the EQ2 and EQ3 use cases

## Source Tables

| Table | Purpose |
| :---- | :---- |
| edfi.StaffEducationOrganizationAssignmentAssociation | Base table for All staff EdOrg Associations |
| edfi.Staff | Base table for staff details |
| edfi.School | Used to associate Schools to districts |
| edfi.StaffRace | Used to get Staff Race |
| edfi.EducationOrganization | Used for EdOrg Details |
| SchoolCategory | Use to get school category info |
| StaffSchoolAssociationAcademicSubject | Used to get Academic subject of staff assignment |
| StaffCredential | Used to get association between staff and credential |
| Credential | Base Credentials table |
| StaffEducationOrganizationEmploymentAssociationExtension | Used to get Tenure track flag, as outlined in requirements.  **Remove if final decision is to not use Tenure Track flag to indicate Near Retirement.** |
| EducationOrganizationAddress | Used to get Lat/Log for edorgs |
| edfi.Descriptor | Used to get values for various descriptor codes |

## Data Elements

| Data Element | Definition | Ed-Fi Mapping | Logic/Notes |
| :---- | :---- | :---- | :---- |
| TeacherID | Staff ID  | [edfi].[StaffEducationOrganizationAssignmentAssociation] |  none |
| SchoolYear | School Year during which Staff was associated with and EdOrg | Derived from [edfi].[BeginDate] and [edfi].[EndDate] |Calculated value that populates a row for each year between begin data and end date. If BeginDate month is on or after August, then associate with new school year. | 
| BeginDate | Date on which staff was assigned to EdOrg |  [edfi].[StaffEducationOrganizationAssignmentAssociation] | none|
| EducationOrganizationId | Identifier of associated EdOrg |  [edfi].[StaffEducationOrganizationAssignmentAssociation] | none |
| EndDate |  Date on which staff assignment to EdOrg ended | [edfi].[StaffEducationOrganizationAssignmentAssociation] | none |
| StaffAssignmentType | Staff Assignment classification: e.g. Teacher, Superintendent | [edfi].[StaffEducationOrganizationAssignmentAssociation].[StaffClassificationDescriptorId] | none|
| AssignmentSubjectCategory | Subject that staff is assigned to:  e.g. Math, English   | [edfi].[StaffSchoolAssociationAcademicSubject] | none |
| CredentialType | Staff Credential Type:  e.g. Regular/Standard, Emergency | [edfi].[Credential]=>[StaffCredential] | none |
| Campus | Name of assigned School | [edfi].[EducationOrganization] | For District level staff, gets name directly from EdOrg otherwise through School|
| SchoolId | ID of assigned School | [edfi].[EducationOrganization] | none |
| SchoolLat | School latitude |[edfi].[EducationOrganizationAddress] | none |
| SchoolLong | School longitude |[edfi].[EducationOrganizationAddress] | none |
| SchoolSegment | School Segment: e.g. High School | [edfi].[SchoolCategory] | none |
| District |  Name of assigned district | [edfi].[EducationOrganization] | For District level staff, gets name directly from EdOrg otherwise through School |
| LEAId |  Id of assigned district | [edfi].[EducationOrganization] | For District level staff, gets id directly from EdOrg otherwise through School |
| LeaLat | District latitude  | [edfi].[EducationOrganizationAddress] | For District level staff, gets address directly through EdOrg otherwise through School |
| LeaLong | District longitude| [edfi].[EducationOrganizationAddress] | For District level staff, gets address directly through EdOrg otherwise through School |
| RaceEthnic | Staff Race/Ethnicity | [edfi].[StaffRace] | *Logic needs to be adjusted to handle multiple race assignments |
| FirstName | First name of staff | [edfi].[Staff] | Included for testing, but consider removing |
| LastSurname | Last name of staff | [edfi].[Staff] | Included for testing, but consider removing |
| YearsOfPriorTeachingExperience | Number of Years teaching experience | [edfi].[Staff] | none |
| BirthDate | Staff Birthdate | [edfi].[Staff] | used to validate NearRetirement calculation.  *Consider Removing* |
| NewHire | Flag that indicates whether given SchoolYear was first year of staff assignment at an EdOrg | [edfi].[StaffEducationOrganizationAssignmentAssociation].[BeginDate] | Returns "New Hire" when the BeginDate Year corresponds to the School year |
| TenureStatus | Flag that indicates whether staff was "Near Retirement" for given SchoolYear | [edfi].[Staff].[BirthDate] | If staff was 57 or older at the start of a given school year, then return "Near Retirement" |

