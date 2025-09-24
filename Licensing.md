### Power BI License Sharing and Usage

Below is a generic summary of Microsoft's PowerBI licensing models.  Each one comes with pros and cons related to dashboard sharing.  This content is intended to provide helpful guidance in a District's decision making on how to publish and distribute Educator Workforce dashboards.  Recommendations on which licensing model to choose will be specific to each District or Counties circumstances and are not provided here.

| License Type | Internal Sharing (How others in your org can view) | External Sharing (How external users can view) | Other Considerations |
| :--- | :--- | :--- | :--- |
| **Power BI Free** | Cannot share content. Can only view content if it is hosted in a Premium or Fabric (F64+) capacity. | Cannot share content. Can only view content if it is hosted in a Premium or Fabric (F64+) capacity. | Intended for individual use and learning. Users can create reports in their personal "My Workspace" but cannot publish to shared workspaces. |
| **Power BI Pro** | The creator and **all viewers** must have a Pro license to collaborate and view content in a shared workspace. | The creator and **all external viewers** must have a Pro license. External users are added as B2B guests to your Azure AD. | This is the standard license for developers and frequent collaborators who need to publish, share, and analyze ad-hoc reports with other licensed users. |
| **Premium Per User (PPU)** | The creator and **all viewers** must have a PPU license. Pro users cannot view PPU content. | The creator and **all external viewers** must have a PPU license. | A cost-effective way to access Premium features (e.g., larger models, AI features, deployment pipelines) without purchasing a full capacity. |
| **Premium Per Capacity** | A Pro or PPU user publishes content to the capacity. **Any user, including Free license holders**, can then view the content. | A Pro or PPU user publishes content to the capacity. **Any external user, including Free license holders**, can then view the content. | Ideal for large-scale distribution to many "view-only" users. Provides dedicated processing power, larger datasets, and higher refresh rates. |
| **Microsoft Fabric Capacity** | Similar to Premium, but with a key difference: A Pro or PPU user publishes content. **Free users can only view if the capacity is an F64 SKU or higher**. For F-SKUs below F64, viewers still need a Pro license. | Same as internal sharing: **External Free users can only view if the capacity is an F64 SKU or higher**. Otherwise, they need a Pro license. | Fabric integrates Power BI with other data services. This is the go-forward capacity model for new enterprise customers, replacing the old Power BI Premium 'P' SKUs. |
| **Power BI Embedded** | N/A (Used for embedding in applications, not direct internal sharing via the Power BI service). | Allows users of a custom application (e.g., a customer portal) to view embedded content **without needing any Power BI license**. | Licensed through Azure. The price is based on capacity and usage ("renders"). This is for developers building analytics into their own apps for customers. |

**Further Reading**

* [Microsoft License Documentation](https://learn.microsoft.com/en-us/power-bi/consumer/end-user-features)
* [What is PowerBI Premium](https://learn.microsoft.com/en-us/power-bi/enterprise/service-premium-what-is)
* [Microsoft Fabric licenses](https://learn.microsoft.com/en-us/fabric/enterprise/licenses)
* [How to Distribute PowerBI Content to External Users](https://learn.microsoft.com/en-us/power-bi/enterprise/service-admin-azure-ad-b2b)
* [Overview of Embedded Analytics](https://learn.microsoft.com/en-us/power-bi/developer/embedded/embedded-analytics-power-bi)

