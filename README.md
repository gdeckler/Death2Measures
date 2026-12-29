# Death 2 Measures

Find where a measure or column is used before removing it from a Power BI model. Trace dependencies into report visuals, check what the scan covered and preview the impact of a change.

**[Download Death 2 Measures 1.31.4 for Windows x64](https://github.com/gdeckler/Death2Measures/releases/download/v1.31.4/Death2Measures-1.31.4-win-x64.msi)** · [Release notes and SHA-256](https://github.com/gdeckler/Death2Measures/releases/tag/v1.31.4) · [Installation](#install-for-yourself-or-everyone) · [Troubleshooting](#troubleshooting)

Death 2 Measures includes a 60-day trial and accepts a Death 2 Tabular 3 production license. Press **F1** in the app to open this manual offline.

> **About the installer**
>
> Death 2 Software signed this MSI with the same self-signed certificate used for Death 2 Tabular 3. Windows may show an unknown publisher. The release notes list the installer hash and certificate fingerprint.

## User manual

| Task | Chapters |
| --- | --- |
| Get started | [A first scan](#a-first-scan) · [Open projects and files](#open-projects-and-files) · [Read coverage and findings](#read-coverage-and-findings) |
| Review a removal | [Filter and remove objects](#filter-and-remove-objects) · [Backups, recovery and Desktop](#backups-recovery-and-desktop) |
| Connect and scan | [Power BI and Fabric sign-in](#power-bi-and-fabric-sign-in) · [Choose a workspace scan](#choose-a-workspace-scan) · [Follow a shared model](#follow-a-shared-model) |
| Administer models | [Administrators and My workspace](#administrators-and-my-workspace) · [Analysis Services and XMLA](#analysis-services-and-xmla) |
| Trace dependencies | [Explore a model](#explore-a-model) · [Trace queries and source columns](#trace-queries-and-source-columns) · [Cleanup and storage](#cleanup-and-storage) |
| Check quality and performance | [Quality, visuals and DAX errors](#quality-visuals-and-dax-errors) · [Measure tests and visual timing](#measure-tests-and-visual-timing) |
| Review access and activity | [Roles, access and subscriptions](#roles-access-and-subscriptions) · [Usage, reports and activity](#usage-reports-and-activity) · [Refresh, jobs and capacity](#refresh-jobs-and-capacity) |
| Save and configure | [Save, reopen and export](#save-reopen-and-export) · [Light and dark mode](#light-and-dark-mode) · [Trial and shared license](#trial-and-shared-license) · [Check for updates](#check-for-updates) |
| Reference | [Command line](#command-line) · [Keyboard shortcuts](#keyboard-shortcuts) · [Troubleshooting](#troubleshooting) |

## A first scan

Open **Death 2 Measures**. The Harbor & Pine practice model opens automatically. It contains sample data so you can learn the workflow without changing a project.

### Trace a dependency

1. Open **Coverage**. Check which model, reports and versions were included. Select a report to inspect its scan coverage.
2. Go to **Objects**, press **Ctrl+K** and search for **Color**. Open its first reference. The measure supplies a conditional background, even though it does not appear in the visible fields.
3. Search for **Unit cost** and follow its tooltip reference. Clearing the search restores the table.

### Plan a change

Under Objects, filter Status to **No local use**. On Harbor & Pine you should see 14 of 55 objects. Choose **Select all → Remove all** to inspect the proposed changes, then cancel.

Clear the selection and filters. Find **Scenario units** and choose **Remove**. Choose **Include dependents** to see why **Projected units** must be handled first. Removing a selection from the review leaves the model unchanged.

> A clean local scan covers only what you supplied. Check external reports, workbooks, ad hoc queries and unpublished consumers before deleting anything.

### Install for yourself or everyone

Save your work, close Death 2 Measures, then open the x64 installer. Use the same choice as your existing installation when updating. Earlier Death 2 Measures 1.30.0 installations used **All users**. A different scope can leave a second copy.

1. Choose **All users on this PC** to install under Program Files. Administrator approval is required. Leave **Add Death 2 Measures to the Power BI Desktop ribbon** checked to add the button for everyone.
2. Choose **Just me** to install under your personal Programs folder. Your Start menu shortcut is private. The app can run without a Power BI button or administrator approval.
3. For **Just me**, select **Add a Power BI Desktop ribbon button for my personal copy** if you want a button. It starts unchecked on a fresh install. This choice includes the optional registration package.
4. Select **Next**, read **Terms and conditions** and open **Third-party notices** to review the bundled components. Return to the terms. If you agree, check **I accept** and choose **Install or update**. Otherwise choose **Cancel**. The app folder contains Terms.txt and THIRD-PARTY.txt.

### Finish the personal ribbon setup

Open **Death 2 Measures** from Start. If you selected the personal button, the app offers to register it on the first normal launch unless it is already available. Choose **Yes** and complete the separate administrator prompt, or choose **No** and continue using the app. To retry later, open **Power BI Ribbon.msi** in your personal installation folder, normally **%LocalAppData%\Programs\Death 2\Measures**.

Power BI reads a common External Tools folder. Everyone can see **Death 2 Measures (Just me)**. It opens only the signed-in Windows account’s own opted-in application. Run Power BI Desktop normally. Restart it after registration. When both buttons exist, **Death 2 Measures** opens the shared installation and **Death 2 Measures (Just me)** opens your personal installation.

### Remove a copy

Use **Windows Settings → Apps → Installed apps**. Removing the personal app leaves the shared button available to other accounts. When nobody uses that button, an administrator can also remove **Death 2 Measures - Personal Power BI Ribbon** from Installed apps. Save reviews and backups in a separate folder before removing any software.

### Practice again

**Examples** includes incomplete scans and connected scenarios. Open **Run history** for past summaries. Press **F1** anywhere in the main window to reopen this manual.

## Open projects and files

Use **Open** to choose a project or file. You can also drop one file onto the main window. Press **Ctrl+O** for the open menu.

### PBIP and PBIR

Keep the .pbip file beside its .Report and .SemanticModel directories. Moving the pointer alone breaks relative references. Select the project, the report definition or the semantic model. Include any other reports that share the model.

A PBIR version in definition.pbir identifies the report reference format. Pages, visuals and their separate schema versions are checked independently. If a schema or expression is unfamiliar, inspect the reported gaps before planning a change.

### PBIX and PBIT

Open the saved file for a read-only scan. An imported model may supply both metadata and report bindings. A thin report needs a matching model. Unsaved changes in Power BI Desktop are outside the saved file.

### Other sources

Use BIM or a TMDL definition for model-only analysis. Add report definitions when available. Historical snapshots are evidence of a previous scan. Reopen the current project before editing.

> If a source changes during review, press F5 to rescan. Verify all selections against the new results.

## Read coverage and findings

The Coverage screen identifies the scan boundaries. Read the model, report, visual and expression checks together. Open a finding to see its evidence.

### Interpret object states

**No local use** means the scanned sources did not show a consumer. It cannot rule out dependencies outside those sources.

**Observed** indicates a positive reference. Follow the location to identify the report, page, visual, format, filter or model expression involved.

**Protected** covers objects retained for a structural or explicit reason. Relationships, keys, sorting, security and model behavior may require them.

**Partial or unknown** findings identify missing evidence. Read what could not be resolved. Supply missing reports or models, correct a broken reference or resolve the unsupported expression. Keep confirmed uses while addressing the gap.

### Thin and shared reports

Check the model ID and workspace before pairing a report. A matching display name alone can identify the wrong model. Follow linked reports across the allowed workspaces and check their coverage individually.

## Filter and remove objects

Open **Objects**. Combine a text search with filters for the table, kind, classification, report or confidence. To review candidates in bulk, choose **No local use**, then **Select all**.

### What selection does

Select all applies to the rows that match the current filters. The button changes to **Deselect all**, which clears that set. Existing selections outside the filter may still appear in **Review set**. Review the count before continuing.

### One object or a group

Open an object and choose **Remove** for a preview. For selected matches choose **Remove all**. Inspect the exact names, the model and the proposed order before confirming. A preview alone makes no edit.

### Include consumers or dependents

Removing a measure alone can leave another measure broken. In Review set, choose **Include consumers** to inspect the dependency chain. In the removal preview, use **Include dependents** or start with **Remove with dependents**. Review the additional objects and protected references. Resolve blockers or reduce the selection. Structural and security checks still apply.

> Preview the whole change and keep a verified backup. If a filter or command is unavailable, check Coverage, the source type and whether your scan is current.

## Backups, recovery and Desktop

### Local projects

Save pending work and close the project in Desktop. **Remove from model** edits the selected local definition after preview and backup. **Create cleaned copy** writes a separate project where supported. **Export clean TMDL** creates definitions for further review.

Use the proposed output or backup location shown before applying a change. Keep the original and the generated .d2backup separate. Open the actual output, rescan it and test affected visuals before adopting it.

Use **Open → Restore a backup** to recover a trusted backup into a new folder. When available, **Restore fields** recovers selected measures or columns. Confirm the model identity and review conflicts before saving.

### Power BI Desktop

After ribbon setup, restart Power BI Desktop. Open the PBIX and select **External Tools → Death 2 Measures** or **Death 2 Measures (Just me)**. The ribbon passes the current server and database to the app. Verify the report file and model name before proceeding.

From a saved PBIX scan choose **In Desktop** when offered. Follow the transfer instructions and recheck the selected objects in the live model. Save a separate PBIX copy in Desktop after validating the result. A saved PBIX archive is never patched directly.

### Hosted models

A hosted change affects a shared service. Use a test model, check the workspace and model ID, confirm XMLA write permissions and save the recovery materials first. Accept only the exact proposed change. After applying, check the automatic rescan. Keep the same review and account open to use **Restore fields**. Reconnecting ends the in-memory restore option.

> Keep the recovery files on the same trusted Windows profile. A failed confirmation or a changed model calls for a fresh scan.

## Power BI and Fabric sign-in

Use **Workspaces → Connect to Power BI & Fabric → Sign in**. Choose your work or school account in the Microsoft dialog. The desktop app uses Windows Web Account Manager and the same registration as Death 2 Tabular 3. If the broker is unavailable, MSAL can show its sign-in dialog inside the app. Neither route needs a browser tab. Signing in alone requests workspace read access without listing workspaces.

### Choose the scope

Browse the workspace list or enter a workspace name, ID or groups link. Check the names and IDs returned. Select only the workspaces needed, choose the metadata to collect and click **Scan selection**. Personal workspaces and administrator operations use their own explicit paths.

### Permissions

A work account needs access to the selected resources. Microsoft may request delegated permissions for an additional service. Check the requested access with your administrator. A successful sign-in does not guarantee permission to inspect a model, read a definition or run an administrator operation.

### Reconnect

The default connection reuses the selected account for up to 15 minutes. Inventory scans release their directories when finished. Hosted reviews retain the selected scope in memory for rechecks and restore. Reopen the connection panel to **Switch account** or **Disconnect**. Both actions end the previous app session. Closing the app clears it too. Windows retains its own accounts. Credentials never belong in a project file.

> If sign-in fails, check access to Microsoft and the work account. Share the error code and the client ID from **Check sign-in** with your administrator. Keep tokens and authentication codes private.

## Choose a workspace scan

Use **Check sign-in** to verify the bundled Microsoft client locally. It shows the MSAL version and public application ID. Use **Sign in** to authenticate.

### Find exactly what you need

Enter one workspace name, ID or link per line. Choose **Find workspaces** or press **Ctrl+Enter**. If names repeat, use an ID. To browse instead, leave the box empty and choose **Browse workspaces**. If prompted, choose **Sign in and list**. With an active account the list opens directly. Use the filter to narrow the list and check the IDs before you scan.

Select up to 50 workspaces in the returned list. A narrower scan can finish faster. A name match never extends the scan to another workspace implicitly.

### Enable hosted removal

Choose **one shared workspace**. Next to **Scan selection**, click **Enable hosted removal**. Filter by model name or ID, select the model and check both IDs. Choose **Open hosted review**. The app connects to XMLA with the signed-in account and reads the published reports that reference that model. You do not need to enter an XMLA address.

If you already scanned one or more workspaces, choose **View models**, select a semantic model and click **Enable hosted removal**. This checks linked reports across those workspaces. The same button appears on **Coverage** and **Objects** for a model inspected from the live scan. Attached local files stay in that review. Select the fields again after the live check. A saved or imported inventory cannot authorize a change.

**Scan selection** opens a read-only inventory. **Open hosted review** prepares a fresh review. Neither changes the model. A read-only workspace, personal workspace, expired account or unresolved model cannot start a live change.

### Check report coverage

Review the published reports on **Coverage**. For paginated reports without model IDs, opt into **Check paginated reports without a listed model ID**. Only use it when authorized to inspect those definitions. A matching paginated report protects fields in its saved queries. If a report lists a single source belonging to another model, the app skips its definition. Conflicts and missing evidence block removal. To include reports in additional workspaces, scan the workspaces together and start from **View models**.

The service may require read and write access to a report to return its layout. If that read is denied, confirm access with your administrator. **Allow a permission prompt for Fabric definitions** starts checked. It permits Microsoft to ask for Item.ReadWrite.All when needed. An unavailable or conflicting layout blocks hosted removal. If no service layout is found, connect at least one saved Power BI report using **Connect files**. Check other workbooks, unpublished reports and external consumers separately.

Use **Rescan** to refresh published layouts. A changed report or model invalidates a pending approval. Recheck **Objects → No local use**, then **Remove** or **Select all → Remove all**. Review the proposed fields and the recovery folder. Choose **Check hosted change**. Cancel here for a safe test. The final approval requires a recoverable original, confirmed consumer coverage, edit rights and the exact model name.

> A live XMLA edit affects everyone and can prevent future PBIX downloads. Keep an independent original. A private recovery folder contains unencrypted metadata and cannot replace a full model backup.

### Choose the evidence

**Report pages** reads page names. **Report layouts** requests saved report structure, including the visuals that can provide evidence of field use. A page list alone cannot prove a field is unused.

**Fabric items and capacity** matches Fabric items to Power BI content. **Fabric definitions** adds supported item definitions. **Model details via XMLA** reads model metadata when the workspace and account permit it. Use **Source connections** for lineage.

Select refresh history before adding schedules or Spark sessions. Storage discovery and SQL schema reads are separate choices. Schema reads use the bundled SQL client to inspect table, view and column metadata.

### Read the result

Review each workspace's service gaps. Check that both the expected model and report are present and that the binding is correct. Open the report or model for details. Save the inventory for an offline review if you need to revisit it.

> On a new Microsoft connection, **Allow a permission prompt for Fabric definitions** starts checked. The app tries existing access first. If a definition needs Item.ReadWrite.All, Microsoft may ask for consent. You can decline. Clear the box before browsing or finding workspaces to require an existing grant for definitions. The checkbox grants no permissions. The inventory remains read-only and the default scan skips definitions.

### Where scan results appear

Open **Workspace results** for counts. To browse the inventory, open a workspace row or choose **View models**. Use the **View** list under the count tiles, immediately left of **Workspace**. **Item lineage** also opens from the link beside **Workspace results**. Select **Reset** to clear filters if expected results are missing.

- **Fabric definitions** populate **Semantic models**, **Reports**, **Notebooks**, **Dataflows** and **Code search** where supported. With XMLA selected, model details come from XMLA.
- **Refresh and job history** appears in **Refreshes & runs**. Select an item for **Job review** or **Item runs** when available.
- **Report layouts** appear under **Reports**. Select a report with saved visuals and choose **Report visuals**. For an RDL, choose **Paginated review**.
- **Gen1 dataflow queries** appear under **Dataflows**. Choose a dataflow with parsed queries and select **Browse queries**. Use **Code search** to find M text.
- **Dashboard tiles** appear as links in **Item lineage**, between **Notebooks** and **Fields** in the View list. Type **Dashboard tile** in **Find**. These are links to reports or semantic models. Tile images and values are excluded.
- **Source connections** also feed **Item lineage**. Use **Fabric storage**, **Access**, **Apps & audiences** and **Subscriptions** for the corresponding checks.

A failed layout read leaves a partial check on the report. A bracketed DEF code identifies where the response could not be verified. To get help, share the code without account information or response data.

A zero count can mean no matching items. Look in **Coverage** for missing access, skipped definitions and failed reads before concluding a workspace is empty. An inventory-only scan can list reports without reading their layouts.

## Follow a shared model

Choose a semantic model in the inventory. Review the report bindings before counting consumers. A single semantic model can serve thin reports in other workspaces.

### Inspect and extend coverage

Use **Inspect model** for model-level analysis. Use **Choose reports** to select associated reports and **Read via XMLA** when additional model details are needed. If a model and its reports are in different workspaces, select the model's workspace first, then the workspaces containing the reports.

Select only the reports you expect to be relevant. Review missing layouts, unmatched references and unavailable workspaces separately. A workspace containing the report may require different permissions from the model's workspace.

### Find downstream consumers

Open **Consumer tree** or **Model impact** to follow the model toward its connected reports and other supported items. Inspect each edge. Compare the result against client files and usage observations before removing a shared measure.

Use **Connect files** from a model review to add the relevant Excel workbooks and paginated reports. Confirm target IDs. Inspect fields marked as protected after each addition. When a workbook connects dynamically, confirm its queries outside the app.

### Local Fabric folders

For a checked-out Fabric project, select the local workspace folder using the workspace source menu. Inspect item types, missing references and dependency chains. This uses the supplied definitions. Live activity and permission history must come from a suitable inventory or export.

## Administrators and My workspace

The regular workspace list excludes personal workspaces. Leave the workspace box empty to see the separate choices for **Admin inventory** and **My workspace**.

### Admin inventory

Use a tenant administrator account with permission to read the required metadata. Review the scope before listing workspace IDs. Choose by name or capacity where possible. Start with a small selection to catch permission or schema issues early.

Check the counts for listed, requested and returned workspaces. Inspect unavailable or inactive workspaces and any service limits. Large inventories can require several scanner batches. A job that timed out needs a fresh review.

Only request additional sources, role assignments, activity or subscription details when authorized. Some administrator details depend on tenant settings even if the initial directory read succeeds.

### My workspace

Choose the separate personal workspace option only for your own content and when appropriate. Its session cannot be mixed into a shared workspace scan. Review coverage and item types before using any findings.

### Organization reports

Use organization and workspace comparisons to identify items added, removed or moved between snapshots. Check the same tenant, filters, date range and IDs before comparing totals. A missing item may reflect a change in the accessible scope.

## Analysis Services and XMLA

Choose **Open → Analysis Services**. Enter the server name or the full supported workspace endpoint, then choose **List models**. Select the exact catalog. Add the reports and client files that use the model before drawing conclusions about field usage.

### Addresses

```text
localhost
localhost\TABULAR
powerbi://api.powerbi.com/v1.0/myorg/Example%20Workspace
asazure://westus.asazure.windows.net/example
```

Use your organization's actual endpoint. Enter a server address without a user name, password or connection-string options.

### Authentication

Local SQL Server Analysis Services uses your Windows identity. A Power BI XMLA endpoint uses the same Microsoft application as workspace scans. Use **Switch Microsoft account** to choose a different work account before listing models. Azure Analysis Services uses the Microsoft tabular client.

A Power BI XMLA connection is scoped to one endpoint and account. If the connection expires, list models again and rebuild the preview. Checking a catalog, inspecting a definition and choosing a model are read operations.

### Hosted removal and restore

You can start with **Power BI & Fabric → Enable hosted removal** or use the Analysis Services picker with a known XMLA address. Opt into hosted review only when authorized to edit the selected model. A writable XMLA endpoint, suitable service permissions and a separate recovery copy are required. Use **Check hosted change** and verify the exact model name, target and affected fields. The confirmation expires after ten minutes.

Type the model name exactly. Only the final **Remove from Power BI** or **Restore to Power BI** action starts a live change. Microsoft may ask for Dataset.ReadWrite.All at this point. The model, field set and recovery material are checked before commit.

> Practice first with Examples → Hosted removal. The example runs in memory. Save the recovery material in a private location and complete your checks in the original session.

## Explore a model

Choose **Explore**. The tools on this page inspect the current scan. Use **All tools** to return to the list.

### Code search

Search DAX and Power Query by object name or expression. Choose a language, use case matching if needed and check duplicates. Follow a match to its object to see the formula and traced dependencies. Identical text can behave differently under a different filter context.

### Dependency tree and relationships

Choose an object and follow its inputs to see what it reads. Follow consumers to see what may break if you change it. Use **Table relations** to check cardinality, filter direction and inactive relationships.

### Where used and Usage checks

Inspect references by report, page and visual. Check conditional formatting, tooltips, filters, field parameters and hidden pages. Use **Usage checks** to review positive evidence and unresolved references together.

### Compare and document

Use **Compare** for two available models or reports. Review similarities and differences, especially object names, formulas and page structures. Weights affect the overall comparison score. Open the underlying differences before deciding which version to keep.

Choose **Save documentation** for files you can review outside the application. Include formula text only where the destination is suitable.

## Trace queries and source columns

Use **Explore → Source columns** for a field's source or choose **Source lineage** for a wider diagram. Select a model table, trace a column back to the relevant query or partition, and inspect the saved Power Query step.

### Follow a column through a transformation

Inspect the input and output names at each step. Look for renames, merges, expanded records and removed columns. Use **Open in code search** when a step requires more context.

In a workspace inventory, use the query map and applied steps to follow columns toward storage and report locations. A missing connection, dynamic source or unavailable definition leaves a gap.

### Save the evidence

Use **Save lineage** and choose the required scope. Reopen the diagram and accompanying details. Check a known route in both directions before sharing it.

### Review changes on a copy

Practice with **Examples → Query cleanup**. Read the proposed query and field changes and compare the resulting definition to the original. Reopen the cleaned project in Desktop and check refresh behavior before replacing a working report.

> Source expressions can contain server names, query text or sensitive values. Keep code, diagrams and exports in an approved location.

## Cleanup and storage

The **Cleanup** guide groups potential savings and quality findings. Try **Examples → North Pier** to see hidden pages, unused fields and visual locations.

### Compare impact

Choose a category and inspect its evidence. Preview fields to see the proposed affected objects. **Compare impact** helps compare selections and their remaining blockers. Choose **Save guide** for the complete review.

An off-page visual or an apparently empty page can still be used through a bookmark. Inspect hidden visuals, navigation and tooltips before deciding what to remove.

### Storage

Open **Storage** to compare measured allocations and identify large fields with no observed local use. Check the source and revision of the size evidence. An unknown size is distinct from a measured zero.

A total of measured field bytes describes the supplied model. Compression, relationships and dictionaries can affect the actual savings after refresh. Compare another measurement after applying and refreshing a copy.

### Whole tables and calculated tables

A selection that removes the remaining fields of a table needs a separate decision. Inspect the table's consumers and the option to keep tables. Use **Choose calculated tables** where offered. Check inputs that will remain in the model and the calculated table's dependents before exporting TMDL or creating a copy.

## Quality, visuals and DAX errors

Start at **Coverage → View checks**. Filter the findings by topic or affected item. Follow the reference to its source. **Save all checks** preserves the complete results even while you are reviewing a filtered list.

### Report quality

Open **Report quality** to inspect report and visual checks. Follow a visual to the corresponding report and page. Inspect hidden or unplaced visuals, stale field references and formatting expressions. Verify the corrected report in Desktop and rescan.

For practice, compare **Examples → Fare audit** with **Fare audit · fixed**. The fixed example is a separate input. A smaller finding count matters only when the affected report and model still have comparable coverage.

### Best practices

Open **Explore → Best practices**. Choose the semantic model or an individual report. The two use separate scores. **Checked** counts the enabled rules with all required inputs. A rule with findings can be fully checked. Use **Show → Limited** to see the missing evidence. Disabled rules add no points.

Choose **How scores work** to see the arithmetic. For a model, add the weighted points and multiply by the base-10 logarithm of the number of tables, columns, measures and relationships. Round once to the nearest whole number. A model with 239 weighted points and 126 objects scores 502. Each report uses the sum of its points directly. Lower scores mean fewer weighted findings.

One affected object usually contributes its rule severity. Identical expressions count once per group. Some built-in report limits charge for each excess item. Expand the rule to see its units and points. When checks lack required inputs the app shows an observed score and withholds the complete grade.

### Complete an evidence check

For a live model, open the report in Power BI Desktop and use **External Tools → Death 2 Measures**. Refresh the scan after a model change. The reader can request storage metadata for the columns at both ends of a bidirectional relationship. A denied read leaves the affected check limited.

For a saved project, keep the PBIP, Report and SemanticModel folders together. A locally saved **.pbi/cache.abf** can provide data types and column statistics when the cache matches the saved model. Save the refreshed project in Desktop and rescan if evidence is missing. A project checked out from source control may have no local cache. Do not copy caches between projects or publish them as source files.

A formula containing a URL can still supply its structure for analysis. The original literals stay out of the exported rule review. A withheld expression without enough structural evidence remains limited. A complete local rule score does not certify that customer reports, workbooks or other external dependents were found.

### Create custom rules

1. Choose **Rules → New rule**. Give it a title. Severity 1, 2 or 3 is the number of points per matching object.
2. Select **Objects**, a property and **Flag when**. The condition describes a violation. To require a prefix, use **does not start with**. To flag a large model, select **Model → Measures → is above** and enter **10**. A model with 14 measures produces one match.
3. Choose optional visibility, table or page filters where offered. Select **Match case** for case-sensitive text. For DAX functions enter the function name without parentheses. Quoted text and comments do not count as calls.
4. Add a short recommendation, then choose **Add rule → Apply rules**. Search for the rule ID in the results. Check the model for model rules and select a report for page or visual rules. A custom threshold charges once per matching object regardless of the overage.

Use the **Custom** group to edit, duplicate, disable or remove rules. Edits stay in a draft until applied. **Cancel** leaves the current score intact. **Restore defaults** clears custom rules and resets built-in weights and thresholds in the draft. Save a review first if you want to reuse the current profile.

### Share a profile

Choose **Save review**. Open **Best practices.html** for a readable report or use **Rules.csv**, **Findings.csv** and **Practice.json** for analysis. Open **Rules → Import profile** on another scan, choose **Profile.json**, then apply. Use the same profile and scope for fair comparisons.

Each profile contains 65 built-in settings and up to 100 optional rules with IDs U001 through U999. The targets are model, table, column, measure, hierarchy, report, page and visual. Custom rules use predefined comparisons and whole-number thresholds from 0 to 1,000,000. They never execute user code. Older profiles without custom rules are supported.

> Profiles contain your titles, conditions, comparison values and recommendations. Do not enter secrets. Share the profile alone when the findings and item names should stay private.

### DAX errors

Use the calculation findings to locate a saved error or an unresolved expression. Trace both the referenced object and the report that uses it. A static check cannot reproduce every execution context. Run the measure tests when an eligible local model is available.

## Measure tests and visual timing

### Test a measure

Open **Coverage → DAX errors → Test measures** on a supported local Import model. Select the measures, choose **Review tests** and read the proposed queries and scope before running. Evaluation can take time and can place load on the active model.

Inspect passes, errors, skipped tests and durations. Open the details for a failing measure and use **Trace measure** to locate its consumers. A passing test covers the tested context only.

Try **Timing Lab** to rehearse. Select all shown, review the tests and run the recorded example. The sample contains eight passes and one error.

### Compare recordings

In Power BI Desktop, record the visual interaction with Performance Analyzer and export its JSON. Repeat the same interaction with equivalent filters, pages and cache conditions for a meaningful comparison.

In **Workspaces**, choose visual timing, supply the recordings and read them. Review total time, DAX query time, rendering and other work. One visual can update multiple times. Match the visual IDs and individual updates before comparing durations.

To practice, use **Try visual timing → Read recording → Compare runs**. Open a slower result or a failure to see its recording details.

## Roles, access and subscriptions

### Security roles

Open **Explore → Roles & security** to inspect filters and object permissions. A workspace role review can compare role definitions and assignments across models. Explicitly empty membership and withheld membership have different meanings.

Inspect the role filters and any restricted tables or columns. Enabling **Show names and DAX** can expose private information. Include these details in exports only when authorized.

### Access routes

Start with the workspace or item. Check the principal type and access path, such as a workspace role, a direct assignment or a group. If group expansion is unavailable, record that limitation. A missing assignment alone does not prove a person has no access.

Compare app audiences against the expected roster. Check the app, audience and item IDs, then distinguish direct access from distribution through an app.

### Report subscriptions

To see friendly names, select **Subscriptions · admin** in the shared workspace picker. Then select **Show subscription names** before scanning. The option starts off. Select **Workspace roles** if you also want to use names already available with those roles. No extra directory request is made for names.

In **View → Subscriptions**, choose a schedule to see its owner and recipients. Use **Show directory IDs** to check the matching IDs. Missing, conflicting and ambiguous names fall back to the directory ID. A missing ID cannot be resolved from a similar name. The schedule itself can still be identified by a GUID.

**Review schedules** masks identities by default. Choose **Show IDs → Show private details** to see available names beside IDs in the People and Expanded tables. The added names belong only to the live review. Saving an inventory or even a private subscription export keeps the recorded IDs without the additional display names.

Use subscription metadata to review the target report, enabled state, delivery frequency and dates. Check unavailable schedules and unresolved recipients separately. A subscription record cannot prove that a mail message was delivered or opened.

### Custom visual licenses

Visual license review compares visual placements and supplied licensing information. To activate Death 2 Measures itself, open **Settings → License**.

## Usage, reports and activity

Select the workspace, report or model you want to study. Set the date window first and check whether the current day or other partial days are included. Use the same time basis when comparing exports.

### Daily views

From **Usage metrics**, choose the report or workspace and review the date range, column mapping and supported usage model. Inspect **Review request** before choosing **Read with Microsoft**. These reads use fixed queries for the selected metrics. They require appropriate access to the usage model.

When importing exported counts, check the overlap policy. Match report IDs and page IDs where available. For cleanup, use **Load usage** and check whether all expected days are covered.

### Distinguish the measurements

A report open is different from a page view. A user can visit several pages during one opening. An initial render duration measures a different event from a refresh or a visual update. Select the corresponding report openings, page visits or timing view.

### Activity and clients

Add activity in the relevant workspace review. Check the period, unique events, excluded clients and import warnings. Inspect service clients or workbooks to find model uses that a report-only scan misses. Compare changes across equivalent windows.

> A blank period is missing evidence. Record zero usage only when a complete source explicitly reports it.

## Refresh, jobs and capacity

Choose **Refresh and job history** when scanning a workspace. Add **Schedules and Spark sessions** if supported. In the inventory, choose a model, dataflow, pipeline or notebook and inspect the job review.

### Investigate a failure

Filter by workspace, item, period and status. Match the run ID to the refresh details. Check the start and end times, duration and supplied diagnostics. Compare recurring failures with the schedule. Jobs with no final status may still be in progress.

Use the refresh-log view for a supported exported detail file. Match the item or run before joining records. A log can contain sensitive infrastructure details.

### Capacity metrics

Try a scan without signing in. Choose **Workspaces → Open capacity matrix → Try daily example → Expand all**. Canal operations shows two items and three operations. The example covers 14 days and totals 3,167 CU seconds. Choose **Daily compute** for the 42 underlying observations.

The workspace scan lists the assigned capacity, SKU, region and state. **Unknown** in the CU seconds column means no measurements match the current scope. An observed zero displays as 0. Elapsed job times cannot supply capacity unit usage.

If an inventory is already open, choose **View → Capacity → Open capacity matrix**. The same action is available from **CU history**. You can also choose **Change source** at the top of the inventory, type **matrix** in **Find a source** and select **Open capacity matrix**. The matrix is a separate review and leaves the inventory unchanged.

For a connected **Analyze in Excel** workbook, choose **Workspaces → Open capacity matrix → Choose export**. Select the Fabric Capacity Metrics XLSX. A connected workbook identifies the metrics model. It may contain only pivot labels on disk. Excel can be closed.

1. Check the model ID in **Daily capacity history**. Enter the exact name of one non-personal workspace on the capacity. Choose 1, 3, 7 or 14 days. The default excludes today in UTC. Use **Include today** for the still-changing current day.
2. Choose **Fetch history**. The app signs in with Microsoft and requests only workspace and item metadata and daily operation totals. It uses the model ID with fixed Power BI queries. It does not refresh the file, follow its links or run commands stored in the workbook. You need existing read and Build access to the metrics model and Execute Queries enabled by your administrator.
3. Expand the capacity, workspace, item type, item and operation. Parent totals include their children. **CU s** means capacity unit seconds. Do not add parent and child totals together. A missing day is unknown. A measured zero is a value. Counts of users across operations are not distinct viewers.
4. Choose **Save review** to keep a private copy. Keep **History.json** beside **Inventory.json**. Use **Workspaces → Open capacity matrix → Reopen history** by selecting History.json. Reopening is offline and needs both files.

### Extend a daily history

Select the connected workbook again and choose **Choose history** before fetching. Select a previous History.json for the same workspace, capacity and items. Identical daily measurements count once. Conflicting totals stop the merge. Check the dates before selecting **Accept changed totals for overlapping days**. Save to a new folder. Your earlier history stays intact.

The fetch window is at most 14 dates. Extending a saved review can keep a longer series. If the directory or capacity changed and old IDs no longer resolve, keep the earlier review separately. No matching items or no activity in the interval cannot establish zero consumption.

### Static exports and timepoints

Use **Choose export** with a summarized matrix CSV or a static XLSX for a fully offline review. Use English headers. A period total cannot supply missing dates. Use the timepoint view for individual intervals and the daily history for trends. Check uncovered dates, duplicate rows and overlapping intervals before relying on totals.

## Save, reopen and export

### Keep a private session

Press **Ctrl+S** to save a supported review to a .d2session file. Choose a private folder and wait for file verification. Use **Open → Saved session** to inspect the result offline in the version that saved it.

Saved sessions can contain business names, model expressions, metadata, permissions and usage. They are not encrypted by the app. No live token, editing approval or active restore session is saved.

### Continue against current data

Open the current project and choose **Open → Resume saved review**. Select the appropriate session or findings.json. Review matches, missing objects and changes. Old approvals do not carry over. **Run history** helps you locate past work.

For a 1.29.1 review, use the original project folder name and model path. The engine uses both to identify a local project. A renamed copy requires a fresh review. A compatible .d2backup restores the project documents, which can exclude optional external measurement files. Reattach those measurements separately.

### Export the results

Press **Ctrl+E** or choose **Export review** in a current model analysis. Choose a new destination. Inspect the preview, save and open the resulting files. Check object counts and the selected scope. Individual tools also offer exports specific to their results.

Choose **Save inventory** in a workspace review to retain its supported metadata. Keep related files together. A list filtered on screen can differ from a complete export. Read the export summary for the included scope.

### Project recovery

A review export or a saved session is different from a model backup. Keep the verified .d2backup, a separate trusted copy of the original project and any private recovery materials required for the operation.

## Light and dark mode

Choose **Settings → Appearance**, or press **Ctrl+,** in the main window. Choose **Light** or **Dark**. The selected option changes the interface immediately. You can keep your current scan, filters and selections while switching.

### Remember the preference

The app stores your choice for your Windows user. Close and open Death 2 Measures again to check it. If Windows cannot save the preference, the change still applies to the current session. Check that your profile can save application settings.

The appearance setting affects the desktop app. Exported documents retain their own formatting. Windows and Microsoft control the appearance of the sign-in dialog.

### Find help

Press **F1** or choose **User manual**. Press **Ctrl+F**, type a few words such as “PBIX”, “role” or “remove”, and press Enter. Choose a matching chapter. Clear the search for the whole book. Use the previous and next controls to continue reading.

## Trial and shared license

Open **Settings → License**. The status shows the remaining trial time or the end of an activated serial. A Death 2 Measures license is separate from your Microsoft account and Power BI service access.

### First use

An unlicensed copy starts a 60-day trial on first use. The desktop app and command-line analyses share that trial under the same Windows user. Time is measured in elapsed days, including days when the app is closed. Updating the app preserves the original start date.

At expiry, activate a license to continue analysis. Your existing projects, backups and exports remain on disk. If the clock check prevents access, verify the Windows date, time and time zone before trying again.

### Use a Death 2 Tabular 3 license

Death 2 Measures reads the same production key as Death 2 Tabular 3 when it is saved for this Windows user. Current production keys begin with D2T3-K1-. The key is verified locally. Existing trials for other products are separate.

To activate, paste one complete production key into the masked box or choose **Open file** and select a text file containing one key. Choose **Activate**. Confirm that the page shows **Activated** and the main window shows **Licensed**. A valid activation updates the shared production license for both products.

An invalid key leaves the current license in place. Verify the prefix and the complete key. Do not paste a password, activation key or Microsoft token into a support message.

> The shared production key is protected by Windows for this user. On another device or Windows account, use the original key through the activation screen.

## Check for updates

Choose **Settings → Updates → Check for updates**. The page shows the installed version. A check contacts the public stable releases for gdeckler/Death2Measures on GitHub. Checking is optional. Opening a project does not automatically request an update.

### When a new release appears

Review the offered version and size. Choose **Later** to keep working without a download. Choose **Download and install on exit** to stage the Windows x64 installer. Wait for verification to finish before closing the app.

Save your work. Close other instances of Death 2 Measures and Power BI Desktop. You can still choose **Cancel installation on exit** from the Updates page before quitting.

### Install on exit

Exit Death 2 Measures normally. The helper waits for the app to close, checks the release again online, and verifies the file size, SHA-256 and Windows Installer identity. Check the selected scope and ribbon option, then review the terms. A personal installation preselects Just me on an in-app update. Windows may request administrator approval for shared components.

After setup, reopen the app and confirm the installed version on the Updates page. If you launched a portable copy, setup updates the installed app. Open the updated version from Start.

### No update is offered

No public stable release means GitHub did not return a published release the app can use. If a package is unavailable or verification fails, leave your current installation in place and try again later. A connection is needed both to stage and to confirm the release after exit.

> A portable copy needs d2measures.exe beside Death 2 Measures.exe for the exit helper. The installer places both files together.

## Command line

The installed command-line tool is **d2measures.exe**. Open a terminal in the application folder or supply the full path. Use quotes around paths with spaces. Run **help** for the complete syntax supported by this build.

```powershell
.\d2measures.exe help
.\d2measures.exe describe
.\d2measures.exe license
.\d2measures.exe check-updates
```

These commands show command syntax, the local contract, licensing status or the optional update check. The update check alone schedules no installation. To enter a key, use the desktop activation screen. Automated activation accepts a single key from redirected standard input with **license --activate-stdin**.

### Scan local files

```powershell
.\d2measures.exe scan --pbix ".\Sales.pbix" --out ".\Sales-review"
.\d2measures.exe scan --root ".\Sales" --model "Sales.SemanticModel" --out ".\Project-review"
.\d2measures.exe scan --instance localhost --database "Sales" --out ".\Server-review"
```

Replace the examples with your file and catalog names. Choose a new output folder each time. Review the JSON response and exit code. Check the generated findings and unresolved inputs before using the result.

### Rule and capacity checks

```powershell
.\d2measures.exe practice --root ".\Sales" --model "Sales.SemanticModel" --rules ".\Profile.json" --out ".\Review"
.\d2measures.exe capacity-history --workbook ".\Fabric Capacity Metrics.xlsx" --workspace "Sales" --days 14 --summary
.\d2measures.exe capacity-history --history ".\Daily\History.json" --summary
```

The workbook command signs in to Power BI. Use **--include-today** to include the current UTC date. Use **--out** with a new folder instead of **--summary** to save private daily history. Use **--merge** with the prior History.json to extend it. Only use **--accept-corrections** after checking changed totals. The history command reopens a saved pair offline.

### Reopen history

```powershell
.\d2measures.exe scan --session ".\Review.d2session" --out ".\Historic-review"
```

Use the desktop app for interactive review, activation and direct changes. Never put an activation key or access token in command-line arguments.

## Keyboard shortcuts

### Main window

**F1** opens the manual. **Ctrl+,** opens the appearance settings.

**Ctrl+O** opens the project menu. **Ctrl+K** searches objects in an active model review or focuses the current inventory search.

**F5** rescans the active model or refreshes the inventory where supported. Check unsaved changes and retry only when the required sources are available.

**Ctrl+S** saves a supported session. **Ctrl+E** opens export or inventory saving for the current review.

**Esc** closes the current dialog or dismisses the current layer when possible. Tab and Shift+Tab move through controls.

### Other windows

**Ctrl+F** focuses the manual search in Help & settings. **Enter** opens a matching result. **Esc** closes Help & settings.

**Ctrl+Enter** looks up valid workspace entries in the Microsoft connection dialog.

## Troubleshooting

### A scan is partial or a field cannot be removed

Open **Coverage → View checks**. Identify the affected report, visual, model or expression. Check relative project folders, binding IDs and missing external reports. Open the latest saved file, correct the missing input and rescan. A service gap may require permission or a separately supplied local definition.

When the last field in a table is selected, inspect the whole-table decision. A referenced object can also be blocked by a structural dependency, role or measure. Resolve the references before continuing.

### Sign-in did not finish

Choose **Sign in**. If the wrong account appears, choose **Switch account**. **Disconnect** clears the sign-in used by the app. A successful sign-in followed by an empty list may mean this account has no shared workspaces. Use **My workspace** separately. If entries were skipped, try the exact workspace link and check that the workspace is active.

On access denied, confirm the resource and delegated scopes with the administrator. For a throttled request, wait and retry with a smaller selection. For an expired session, reconnect and verify the selected IDs. A definition permission and XMLA access are separate.

If **PROFILE_FORMAT** appears, note the step, affected item type and app version. A response was incomplete or did not match the supported structure. Retry the smallest affected selection. Do not include credentials or private service payloads in a problem report.

### The ribbon button is missing

Confirm you selected a ribbon option in the x64 installer. For **Just me**, open the installed app from Start to finish registration or run its **Power BI Ribbon.msi**. Restart Power BI Desktop and check **External Tools**. A portable launch leaves the ribbon unchanged. If you skipped the component, select it during the next upgrade or reinstall the same scope with it enabled.

### The app or a feature will not open

Use a supported x64 Windows computer. Keep the two executable files together. Make sure Windows can unpack the bundled runtime to the user temporary area. Use the full installer if files are missing. No PowerShell module is required for the app.

Record the version from **Settings → Updates**, the exact action, the short error code and the smallest non-sensitive example that reproduces it. Keep private models, customer names, recovery folders and license keys out of shared diagnostics.
