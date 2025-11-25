## 1. Overview and Architecture
This document outlines the standard procedure for implementing Dynamic Row Level Security (RLS) in Power BI. This architecture leverages Microsoft Authentication (Entra ID/Azure AD) to filter data dynamically based on the authenticated user's identity.

Instead of creating static roles for every data segment, use a single dynamic role. This role utilizes the `USERPRINCIPALNAME()` DAX function to filter a security bridge table, which then propagates filters to the model's fact tables.

## 2. Data Model Requirements

To support dynamic filtering, incorporate a dedicated **Security Bridge Table** into the semantic model.

### The Security Table (`UserDistrictMapping`)
This table links an authenticated user's email address to the specific data attributes (Districts) they are permitted to view.



**Required Schema:**

| UserEmail | DistrictID |
| :--- | :--- |
| user.one@org.com | D-101 |
| user.two@org.com | D-102 |
| user.three@org.com | D-101 |
| user.three@org.com | D-102 |

> **Note:** Establish a Many-to-Many relationship between users and districts (one user may manage multiple districts) by allowing multiple rows per `UserEmail`.

## 3. Implementation Instructions

### Step 1: Configure Relationships
Proper relationship configuration ensures the security filter propagates correctly from the bridge table to the fact data.

1.  Create a relationship between `UserDistrictMapping` (Security Table) and `DistrictDim` (Dimension Table) on the `DistrictID` column.
2.  Set the **Cross-filter direction** to **Both**.
3.  Check the option **Apply security filter in both directions**.

**Rationale:** The filter context originates in the `UserDistrictMapping` table and flows *up* to the `DistrictDim` table. From there, standard One-to-Many relationships propagate the filter *down* to the Fact tables.

### Step 2: Define the Security Role
Define the RLS role within Power BI Desktop using DAX.

1.  Navigate to the **Modeling** ribbon and select **Manage Roles**.
2.  Create a new role named `DynamicSecurity`.
3.  Select the **UserDistrictMapping** table.
4.  Input the following DAX expression:

```dax
[UserEmail] = USERPRINCIPALNAME()

## 7. Official References

For further reading and validation of these patterns, refer to the following Microsoft documentation.

* **[Row-level security (RLS) with Power BI](https://learn.microsoft.com/en-us/power-bi/enterprise/service-admin-rls)**
    * The core documentation covering the end-to-end process: defining roles in Desktop, validating them, and managing membership in the Power BI Service.

* **[Row-level security (RLS) guidance in Power BI Desktop](https://learn.microsoft.com/en-us/power-bi/guidance/rls-guidance)**
    * Best practices for data modeling with RLS. This article specifically details the "Security Bridge Table" pattern used in this guide to handle Many-to-Many user mappings efficiently.

* **[USERPRINCIPALNAME function (DAX)](https://learn.microsoft.com/en-us/dax/userprincipalname-function-dax)**
    * Technical syntax reference for the DAX function used to retrieve the authenticated user's credentials.

* **[Dynamic Row Level Security with Power BI (Video)](https://learn.microsoft.com/en-us/shows/power-bi-security/dynamic-row-level-security-with-power-bi)**
    * A video walkthrough from the Microsoft Power BI team demonstrating the implementation of dynamic RLS patterns.