# Kiz-C EWP: UI runbook (no Toolkit, no service principal)

Everything below is done in the CDF web interface while signed in as yourself. It builds the same model and data as
the Toolkit CDM version. The only extra is that the data model is deployed from CDF's built-in Jupyter Notebook,
which runs as you. That keeps the model identical to the Toolkit version; the GraphQL editor can't express the
untyped links this model uses (comments that point at a scope or a gate, and the NEO / IFS links).

## Pack contents

| File | Use |
|---|---|
| `01_deploy_data_model.ipynb` | Creates the data set, RAW tables, 2 spaces, 13 containers, 13 views and the `KizcEwp` data model |
| `02_entity_matching.ipynb` | Proposes system / subsystem → asset matches (contextualization 06 and 07) |
| `scopes.RawRows.csv` | 815 rows, 99 columns plus `scope_row_id` |
| `project_site_map.csv`, `area_location_map.csv` | Mapping tables for contextualization 04 and 05 |
| `sql/load/` | 13 load transformations, ready to paste |
| `sql/contextualization/` | 7 contextualization transformations |

## Step 0. Ask your CDF admin for access

Add your user (through your IdP group) to a CDF group with these capabilities:

| Capability | Actions | Scope |
|---|---|---|
| Data models (`dataModelsAcl`) | READ, WRITE | Spaces `sp_kizc_ewp_model`, `sp_kizc_ewp_instances` |
| Data models (`dataModelsAcl`) | READ | Spaces `cdf_cdm`, `cdf_cdm_units` |
| Data model instances (`dataModelInstancesAcl`) | READ, WRITE, WRITE_PROPERTIES | Space `sp_kizc_ewp_instances` |
| RAW (`rawAcl`) | READ, WRITE | Databases `kiz_scopes`, `kizc_context` |
| Transformations (`transformationsAcl`) | READ, WRITE | All, or data set `ds_kizc_ewp` |
| Sessions (`sessionsAcl`) | LIST, CREATE | All. Needed for **Run as current user** |
| Data sets (`datasetsAcl`) | READ, WRITE | Data set `ds_kizc_ewp` |
| Entity matching (`entitymatchingAcl`) | READ, WRITE | All |
| Files (`filesAcl`) | READ, WRITE | The data set behind your Jupyter Notebook folder |

Creating a new space, RAW database or data set can need all-project scope. If the notebook fails on those, either
ask the admin to create `ds_kizc_ewp`, the two RAW databases and the two spaces, or to widen the scope for the first run.

## Step 1. Deploy the data model (Jupyter Notebook)

1. Go to **Data fusion > Build solutions > Jupyter Notebook**.
2. Open a notebook folder you have access to and upload `01_deploy_data_model.ipynb`.
3. Run cells 1 to 4 in order. Cell 4 should list 13 views.
4. In **Data modeling**, open `KizcEwp` v1 and check that the views are there.

## Step 2. Load the RAW data (Staging)

1. Go to **Data fusion > Integrate > Staging**. The notebook created the databases and tables.
2. Open `kiz_scopes` > `list_of_scopes`, select **Upload CSV or JSON**, and upload `scopes.RawRows.csv`.
3. For the primary key, choose **scope_row_id**. The key can't be changed later.
4. Check the table shows 815 rows.
5. Upload `project_site_map.csv` to `kizc_context.project_site_map` (key `projectCode`) and `area_location_map.csv`
   to `kizc_context.area_location_map` (key `areaCode`). You'll fill their target columns in step 5.

## Step 3. Create and run the load transformations

For each row below, in **Transformations**:

1. **Create transformation**. Use the name in the table as its external ID and name.
2. Target: **User defined data models** → data model `KizcEwp`, version `v1`, type as listed.
   Instance space: `sp_kizc_ewp_instances`. Action: **Create or update**.
3. Null handling: **Clear existing values**, so a value cleared in Smartsheet is cleared in CDF on reload.
4. Data set: `ds_kizc_ewp`.
5. Paste the SQL file, select **Preview**, check the rows look right.
6. **Run** → **Run as current user**. Wait for it to finish before starting the next.

| # | Transformation | SQL file | Target type |
|---|---|---|---|
| 01 | `tr_kizc_ewp_project` | `sql/load/01_ewp_project.sql` | EwpProject |
| 02 | `tr_kizc_ewp_scope_split_base_subsystem` | `sql/load/02_ewp_scope_split_base_subsystem.sql` | EwpScopeSplitBaseSubsystem |
| 03 | `tr_kizc_ewp_area` | `sql/load/03_ewp_area.sql` | EwpArea |
| 04 | `tr_kizc_ewp_inspection_discipline` | `sql/load/04_ewp_inspection_discipline.sql` | EwpInspectionDiscipline |
| 05 | `tr_kizc_ewp_system` | `sql/load/05_ewp_system.sql` | EwpSystem |
| 06 | `tr_kizc_ewp_subsystem` | `sql/load/06_ewp_subsystem.sql` | EwpSubsystem |
| 07 | `tr_kizc_ewp_person` | `sql/load/07_ewp_person.sql` | EwpPerson |
| 08 | `tr_kizc_ewp_document` | `sql/load/08_ewp_document.sql` | EwpDocument |
| 09 | `tr_kizc_ewp_document_revision` | `sql/load/09_ewp_document_revision.sql` | EwpDocumentRevision |
| 10 | `tr_kizc_ewp_work_scope` | `sql/load/10_ewp_work_scope.sql` | EwpWorkScope |
| 11 | `tr_kizc_ewp_gate_review` | `sql/load/11_ewp_gate_review.sql` | EwpGateReview |
| 12 | `tr_kizc_ewp_inspection_assessment` | `sql/load/12_ewp_inspection_assessment.sql` | EwpInspectionAssessment |
| 13 | `tr_kizc_ewp_comment` | `sql/load/13_ewp_comment.sql` | EwpComment |

Run them in this order. Each one points at records created by the ones before it.

## Step 4. Check the counts

Run cell 5 of the notebook. Expected nodes: EwpProject 2, EwpScopeSplitBaseSubsystem 6, EwpArea 5,
EwpInspectionDiscipline 7, EwpSystem 60, EwpSubsystem 415, EwpPerson 11, EwpDocument 507, EwpDocumentRevision 686,
EwpWorkScope 815, EwpGateReview 2,463, EwpInspectionAssessment 5,705, EwpComment 115.

## Step 5. Contextualization

Same steps as step 3, but use null handling **Keep existing values**, because these transformations only write
their own link fields.

| # | Transformation | SQL file | Target | Edit SQL first? |
|---|---|---|---|---|
| 01 | `tr_kizc_ctx_scope_context_checks` | `sql/contextualization/01_ctx_scope_context_checks.sql` | Staging (RAW) kizc_context.scope_context_checks | No |
| 02 | `tr_kizc_ctx_document_neo` | `sql/contextualization/02_ctx_document_neo.sql` | EwpDocument | Yes, replace `{{ }}` values |
| 03 | `tr_kizc_ctx_revision_neo` | `sql/contextualization/03_ctx_revision_neo.sql` | EwpDocumentRevision | Yes, replace `{{ }}` values |
| 04 | `tr_kizc_ctx_project_ifs` | `sql/contextualization/04_ctx_project_ifs.sql` | EwpProject | No |
| 05 | `tr_kizc_ctx_area_ifs` | `sql/contextualization/05_ctx_area_ifs.sql` | EwpArea | No |
| 06 | `tr_kizc_ctx_system_asset` | `sql/contextualization/06_ctx_system_asset.sql` | EwpSystem | No |
| 07 | `tr_kizc_ctx_subsystem_asset` | `sql/contextualization/07_ctx_subsystem_asset.sql` | EwpSubsystem | No |

- **01** runs now. Its target is **CDF staging area**: database `kizc_context`, table `scope_context_checks`.
  It flags scopes whose document number disagrees with their project or system (22 in the 19 Nov export).
- **02 and 03:** replace every `{{ ... }}` with your NEO model space, model, version, view and property names before
  pasting. Run 02 before 03.
- **04 and 05:** fill `targetSpace` and `targetExternalId` in the two mapping tables (Staging), then run.
- **06 and 07:** run `02_entity_matching.ipynb` in Jupyter Notebook, then review
  `kizc_context.asset_match_candidates` in Staging and set `status` to `accepted` for good matches. Then run 06 and 07.

## What still needs a service principal

**Scheduling.** CDF asks for a client ID and secret the first time you schedule a transformation. Until the Exxon
service principal arrives, rerun the transformations manually after each Smartsheet refresh: re-upload the CSV,
then run 01 to 13.

## Notes

- Scopes are keyed on the Excel row number until the Smartsheet row ID is exported (D-044). Re-upload with the
  same export layout to keep the keys stable.
- The CFIHOS version isn't covered here. It needs Cognite's CFIHOS package deployed first, which is a Toolkit
  deployment.
