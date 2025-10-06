## Staff VIEW
The Staff view feeds the EQ2 and EQ3 use cases. Essential Question 2 asks:  Are there assignments of educators that are connected to higher retention?  Essential Question 3 asks:  *How do educator (including newly hired) counts and characteristics vary across campuses/districts?*

### Prerequisites for Ed-Fi Model
Both of these essential questions have at their heart staff and staff-school association data.  The **edfi.Staff** table is the base table for staff with supporting staff characteristics, such as name, Date of Birth and Years of Experience.  Date of Birth may be considered sensitive identifying information, but is needed for these dashboards as it is used to calculate the "Near Retirement" flag.  The association between staff and schools must be loaded into the **edfi.StaffEducationOrganizationAssignmentAssociation** table.  Note that in Ed-Fi, this base association is not presumed to be with Schools, as staff can be assigned to other types of educational organizations, such as districts.  Because of this, it is imperative that the **edfi.Schools** table be populated with school district associations in order to supply needed school information.

Further, you must ensure that all descriptor values used by your district are loaded into the **edfi.Descriptor** table.

**Special Considerations**
* Both StaffUniqueId and StaffUSI are present in Ed-Fi tables.  StaffUSI should be used for the unique staff identifier across tables.
* The Near Retirement flag is not taken directly from loaded data but is calculated based on staff age in a given academic year using the edfi.Staff.DateofBirth field. It is thrown when staff is at or above age 56.
* The New Hire flag is thrown in the academic year for which a staff is first assigned to an educational organization.
* Regardless of the amount of historical staff data that is loaded, views will limit data displayed to 10 years.
* Because historical school year session data may not always be available in district data sets, school years are treated as starting in August.

The tables below provide details about what data needs to be loaded into the Ed-Fi ODS. 

## Source Tables

| Table | Purpose |
| :---- | :---- |
| [edfi].[StaffEducationOrganizationAssignmentAssociation] | Base table for All staff EdOrg Associations |
| [edfi].[Staff] | Base table for staff details |
| [edfi].[School] | Used to associate Schools to districts |
| [edfi].[StaffRace] | Used to get Staff Race.  Staff with more than one race should be loaded into this table for each associated race and will be displayed as Multiracial in the dashboards |
| [edfi].[EducationOrganization] | Used for EdOrg Details |
| [SchoolCategory] | Use to get school category info |
| [StaffSchoolAssociationAcademicSubject] | Used to get Academic subject of staff assignment |
| [StaffCredential] | Used to get association between staff and credential |
| [Credential] | Base Credentials table |
| [EducationOrganizationAddress] | Used to get Lat/Log for edorgs |
| [edfi].[Descriptor] | Used to get values for various descriptor codes |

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