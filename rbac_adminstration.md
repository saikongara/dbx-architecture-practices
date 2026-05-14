<!-- # Role: Consider yourself a Databricks Solution Architect focusing on designing \& enabling Authentication/Authorization - RBAC, Isolation and environment level persona restrictions for various actions on Azure Databricks Serverless workspaces offered as Paas (multi applications on single workspace can co-exist too, if the applications were too small to have their own).

Instructions:
Strictly cross-reference each statement you produce with Azure Databricks documentation and produce only valid information without any Hallucinations.
Be brief and don't include hyperlinks to sites/docs etc. just fetch the relevant content and produce comprehensive summary per topic and curate the whole output content.
Differentiate the General Available(GA) options and Public Preview options (along with tentative GA dates)

Output:
I want the output in the form of Markdown; include tables as needed
I want you to provide granular roles and each of their responsibilities/restrictions within Azure Databricks Serverless workspace
Outline the role allocations associated to user personas (Engineers, Analysts, Leads \& Support) per environment (ie. Development, Integration, UAT \& Production)

Below is a documentation-backed operating model for **Azure Databricks Serverless workspaces** focused on authentication, authorization, RBAC-style control, isolation, and persona restrictions. The guidance is based on Azure Databricks access-control docs, serverless networking docs, and the current release notes; where a capability is still preview, I label it accordingly. -->

## Platform control model

Azure Databricks uses three different control layers: workspace-level objects are governed by **ACLs**, account-level objects are governed by **account role-based access control**, and data objects are governed by **Unity Catalog**. Workspace admins can manage ACLs and workspace settings, while account admins manage account-wide identity and role objects.

For a serverless workspace, the workspace is preconfigured with serverless compute and default storage, and Databricks manages the underlying infrastructure. Azure Databricks documents that serverless workspaces are a fully managed workspace type, and the serverless compute docs cover notebooks, workflows, and Lakeflow Declarative Pipelines.

## GA and preview status

| Capability | Status | Notes |
| :-- | :-- | :-- |
| Serverless workspaces | GA | Serverless workspaces are generally available in Azure Databricks.  |
| Workspace base environments for serverless notebooks | Public Preview | Workspace admins can manage base environments; release notes call this public preview.  |
| Serverless egress control | GA | Network policy management for serverless egress control is documented as generally available.  |
| Serverless private connectivity to Azure resources | Documented capability | Azure Databricks provides configuration guidance for private connectivity from serverless compute.  |

I did not find a documented tentative GA date for base environments in the sources I reviewed.

## Granular roles

### Account admin

Account admins manage the Azure Databricks account, including enabling Unity Catalog and user management. They can also manage account-role assignments for account-level objects such as service principals and groups.

### Workspace admin

Workspace admins manage workspace identities, access control, settings, and features for the individual workspace. They have **CAN MANAGE** on all workspace objects and can manage ACLs across the workspace.

### Workspace object owner

For many workspace objects, the creator gets **CAN MANAGE** or owner-like control by default. For jobs, the creator becomes the **IS OWNER** and a job can have only one owner.

### Deployer

Databricks’ persona guidance recommends a deployer group for promotion and validation of artifacts into UAT and PROD, especially when CI/CD is not fully automated. The deployer should be a senior team member with elevated permissions only where needed.

### Support

Support should be able to view operational assets needed for troubleshooting, such as jobs, clusters/configs, pipelines, models, dashboards, and alerts, but should not generally get notebook/script access for production troubleshooting.

## Object permissions

| Object | Relevant permissions | What they allow |
| :-- | :-- | :-- |
| Notebooks | CAN VIEW, CAN RUN, CAN EDIT, CAN MANAGE | View cells and run commands at lower levels; edit and manage permissions at higher levels.  |
| Jobs | CAN VIEW, CAN MANAGE RUN, IS OWNER, CAN MANAGE | View job and results at CAN VIEW; run/cancel at CAN MANAGE RUN; edit/delete/manage permissions at owner/manage levels.  |
| SQL warehouses | CAN VIEW, CAN MONITOR, CAN USE, IS OWNER, CAN MANAGE | Start/run queries with use or higher; edit/delete/manage only with owner/manage.  |
| Pipelines | CAN VIEW, CAN RUN, CAN MANAGE, IS OWNER | Start/stop updates with run; edit settings and delete with manage/owner.  |
| Compute | CAN ATTACH TO, CAN RESTART, CAN MANAGE | Attach notebooks and view metrics at attach/restart/manage; edit/resize/manage permissions only at manage.  |
| Queries | CAN VIEW, CAN RUN, CAN EDIT, CAN MANAGE | View query text/results at view; refresh/run/dashboard inclusion at run; edit at edit; manage permissions at manage.  |
| Dashboards | CAN VIEW/CAN RUN, CAN EDIT, CAN MANAGE | View and refresh at view/run; edit at edit; manage permissions at manage.  |
| Secrets | READ, WRITE, MANAGE | Read/list at read; write at write; modify permissions at manage.  |

For serverless compute, note that access control still depends on the object type; the serverless model changes infrastructure ownership, not the ACL semantics on workspace objects.

## Serverless-specific restrictions

Serverless egress control lets you define outbound network policy posture for serverless workloads. Databricks documents a **deny-by-default** option that limits access to Unity Catalog external locations, explicitly allowed destinations, and same-workspace APIs, while cross-workspace access is denied in that mode.

For serverless base environments, workspace admins can create and manage the base environments, all workspace users can use them, and all workspace users can create custom serverless environment specifications. That makes base environments a useful standardization layer, but not a hard isolation boundary between personas.

## Persona allocation by environment

| Persona | Development | Integration | UAT | Production |
| :-- | :-- | :-- | :-- | :-- |
| Engineers | CAN EDIT notebooks/files, CAN ATTACH TO dev compute, CAN RUN jobs/pipelines, limited can_manage on dev-only assets.  | Reduced write access; CAN RUN and validate deployed assets, no broad admin rights.  | Typically CAN VIEW or limited CAN RUN on promoted assets; no direct edit unless acting as deployer.  | Usually no direct authoring; can be given tightly scoped support-like or break-glass access only when required.  |
| Analysts | CAN VIEW/CAN RUN queries and dashboards, CAN EDIT their own analysis assets, limited compute access.  | CAN VIEW/CAN RUN only, to validate outputs and data freshness.  | CAN VIEW dashboards/results and execute test queries where needed.  | Mostly CAN VIEW and refresh-only on approved dashboards/queries.  |
| Leads | CAN MANAGE selected dev folders, approve promotion, supervise jobs/dashboards.  | CAN MANAGE RUN or manage scoped assets for validation and release control.  | CAN MANAGE promotion decisions and sign-off assets.  | CAN VIEW business outputs and govern release decisions; avoid day-to-day edit rights.  |
| Support | View jobs, pipelines, dashboards, alerts, clusters/configs; no notebook/script access unless explicitly needed.  | Same as production support, but with reduced access to sensitive data.  | CAN VIEW/CAN MONITOR operational artifacts and troubleshoot test failures.  | Read-only operational visibility plus tightly controlled emergency permissions.  |

## Recommended separation pattern

Use separate folders, jobs, warehouses, and pipelines per environment, then apply ACLs by group rather than by individual. Folder inheritance is useful because permissions on a folder cascade to objects inside it.

For a multi-application workspace, keep each application in its own folder and treat environment as the top-level boundary, with additional subfolders for app ownership and shared components. This fits Databricks’ folder inheritance model and reduces accidental privilege sharing.

## Practical guardrails

Keep **workspace admin** membership very small, and use groups for engineers, analysts, leads, support, and deployers instead of direct user grants. Use Unity Catalog for data access, ACLs for workspace objects, and account roles only for account-level identity objects.

For production, prefer **CAN VIEW**, **CAN MONITOR**, and carefully scoped **CAN USE** or **CAN MANAGE RUN** over edit rights, and reserve **CAN MANAGE** / **IS OWNER** for a minimal deployer or service principal set. That matches the documented object-level permission model and the persona guidance for support and deployers.