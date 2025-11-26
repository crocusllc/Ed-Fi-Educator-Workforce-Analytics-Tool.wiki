# Technical Specification: Dynamic Row Level Security Implementation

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
```

> **Note:** Use `USERPRINCIPALNAME()` to return the UPN (User Principal Name) in the `email@domain.com` format. Avoid `USERNAME()`, as it may return `DOMAIN\User`, causing mismatches with the Power BI Service.

### Step 3: Administrative Override Pattern (Optional)
To grant specific administrators full visibility without explicit entries in the mapping table, use the following logic:

```dax
[UserEmail] = USERPRINCIPALNAME() || 
USERPRINCIPALNAME() = "admin@org.com"
```

## 4. Execution Logic: The District Filter Scenario

The following sequence details how the system processes a query when a user associated with a specific District accesses the report.

**Scenario Parameters:**
* **User Identity:** `sarah@org.com`
* **Associated Attribute:** District "North"
* **Authentication Method:** Microsoft Entra ID



**Processing Sequence:**
1.  **Authentication:** The Power BI Service resolves the user's UPN to `sarah@org.com`.
2.  **Role Evaluation:** The `DynamicSecurity` role activates. The DAX engine evaluates `[UserEmail] = 'sarah@org.com'` against the `UserDistrictMapping` table.
3.  **Bridge Filtering:** The `UserDistrictMapping` table filters down to rows containing `sarah@org.com`. Consequently, only the `DistrictID` for "North" remains visible.
4.  **Propagation:**
    * The filter propagates to the `DistrictDim` table (due to the "Both" directional setting).
    * The `DistrictDim` table filters to "North".
    * The `DistrictDim` table propagates this filter to the **Sales Fact Table**.
5.  **Result:** The report visualizations calculate exclusively against records associated with the "North" district.

## 5. Service Deployment and Configuration

Configuring the RLS logic within the `.pbix` file is the first step. Enforce the logic in the Power BI Service after publishing.

1.  Publish the report to the designated Workspace.
2.  Navigate to the **Dataset** (Semantic Model) security settings.
3.  Locate the `DynamicSecurity` role.
4.  Assign broad **Security Groups** (e.g., "All Staff" or "District Managers") rather than individual emails.
5.  Validate the logic using the "Test as role" feature in the Service.

**Logic:** Assigning a broad group ensures all users pass through the RLS logic. Users present in the Security Group but missing from the `UserDistrictMapping` table will view blank visuals, preserving data security.

## 6. Troubleshooting RLS

If users report access issues, consult the following common failure points.

| Issue | Potential Cause | Resolution |
| :--- | :--- | :--- |
| **User sees no data (blank visuals)** | **Missing Mapping** | Verify the user's email exists in the `UserDistrictMapping` table. |
| | **UPN Mismatch** | Check if the user's email in the database matches their UPN exactly. Aliases (e.g., `Tom@org.com` vs `Thomas@org.com`) will fail. |
| | **Whitespace** | Ensure there is no trailing whitespace in the database email column. |
| **User sees ALL data** | **Directional Filter** | The relationship between `UserDistrictMapping` and `DistrictDim` is likely set to "Single". Change it to "Both". |
| | **Checkbox Missing** | In the relationship settings, ensure "Apply security filter in both directions" is checked. |
| **Performance is slow** | **Bi-Directional Impact** | Enabling bi-directional filtering on high-cardinality tables can degrade performance. Ensure the `UserDistrictMapping` table is small and optimized. |
| **"View As" works in Desktop but fails in Cloud** | **Function Difference** | Ensure the DAX uses `USERPRINCIPALNAME()`. If `USERNAME()` was used, it may work locally (returning domain\user) but fail in the cloud (returning email@domain). |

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