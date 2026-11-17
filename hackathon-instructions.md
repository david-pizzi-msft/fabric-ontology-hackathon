# Hackathon: Connect Legal Documents and Business Data with Fabric Ontology

## Lab metadata

| Field              | Details                                                                                                                      |
| ------------------ | ---------------------------------------------------------------------------------------------------------------------------- |
| **Status**   | Draft. Ontology import, bindings, data-agent behavior and the complete lab still need rehearsal.                             |
| **Duration** | To be measured during rehearsal.                                                                                             |
| **Scenario** | A fictional law firm wants to connect information extracted from legal documents with its own clients, matters and invoices. |
| **Taxonomy** | noslegal v4.02: selected work types and roles.                                                                               |

## Learning objectives

By the end of the lab you will be able to:

1. Prepare document-derived data and synthetic business data in two Fabric
   Lakehouses.
2. Import an RDF Ontology, bind its entities to data and inspect its
   noslegal concepts.
3. Configure a Fabric data agent to use the data and the Ontology as context.
4. Compare answers with and without Ontology context, including their
   supporting evidence.

## Prerequisites

| Requirement                  | Details                                                                                                                                                                                                       |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Fabric**             | A workspace on an active supported capacity, plus permission to create or use Lakehouses, notebooks, Ontology items and data agents. An administrator may need to enable the relevant preview features.       |
| **Access**             | Permission to read the Ontology and both Lakehouses. Sharing a data agent does not grant access to its sources.                                                                                               |
| **Workshop files**     | This folder, including [the RDF](./ontology/noslegal-workshop.rdf), [sample inputs](./data/inputs/) and [the ingestion notebook](./notebooks/00_ingest_documents.ipynb). |
| **Azure AI** | Access to Azure Document Intelligence and an Azure OpenAI chat deployment, and permission to process the sample PDFs. Live extraction incurs Azure charges. |

**Important:** client relationships, matters and invoice amounts are
fictional, even where an organisation's real name is used. Do not treat
the results as real financial information or legal advice.

### How to use this guide

1. Complete the resource and workspace setup in sections **0.1–0.5**.
2. Upload the inputs and run the Fabric ingestion notebook in **0.6–0.8**.
3. Build the Ontology in **1**, test the data agent in **2**, and compare
   answers in **3**.

---

## Before the lab: capacity and Azure resources

The facilitator should complete this section before participants start. Reuse
approved resources if available; creating additional resources is optional.
Fabric capacity, model usage and Document Intelligence processing can incur
charges. Confirm budget, access, regional availability and data-handling
policies with the resource owners before creating or using them.

### 0.1 Fabric capacity and tenant settings

- [ ] **0.1.1** Obtain an **active** Fabric capacity participants may use.

    - The [data-agent tutorial](https://learn.microsoft.com/fabric/data-science/data-agent-end-to-end-tutorial#prerequisites)
      lists a paid **F2 or higher**, or an eligible P1 or higher with Fabric enabled.
    - Check current feature and region requirements; sizing also depends on
      participant count.

- [ ] **0.1.2** If a new capacity is needed and you have the required permissions:

    1. In the **Azure portal**, create a **Microsoft Fabric capacity**.
    2. Choose the approved subscription, resource group, name, region, size
       and capacity administrator.
    3. Review the cost and settings, then select **Create**.

    Alternatively, a Fabric administrator can use **Admin portal** >
    **Capacity settings** > **Fabric capacity** > **Set up a new capacity in Azure**.

- [ ] **0.1.3** Confirm the capacity is active and the workshop workspace can be
    assigned to it. The workspace administrator also needs capacity contributor
    permission to assign it.

- [ ] **0.1.4** Ask the Fabric administrator to check:

    - **Users can create Fabric items** and **Users can create ontology
      (preview) items** are enabled for participants.
    - **Users can use Copilot and other features powered by Azure OpenAI** and
      the capacity's Copilot configuration are enabled for data-agent use.
    - Any required cross-geo processing and storage settings are permitted by
      your organization's policies. Their necessity depends on the capacity region.

The capacity supports Fabric items and the data agent. It is separate from the
Azure AI resources used by the ingestion notebook below.

### 0.2 Azure AI resources for ingestion

The Fabric data agent uses Fabric's own AI capability; it does not
automatically use the Azure OpenAI deployment configured for extraction.

- [ ] **0.2.1** Identify or create resources for:

    - **Document Intelligence** with the `prebuilt-layout` model.
    - An **Azure OpenAI-compatible** deployed chat model.

    One Microsoft Foundry (`AIServices`) resource may provide both, or you can
    use separate resources. Verify the endpoints and deployment work with the
    notebook.

- [ ] **0.2.2** If you need to create a Foundry resource:

    1. In the **Azure portal**, select **Create a resource** and find **Foundry**.
    2. Choose the approved subscription, resource group, region and unique name.
    3. Configure networking and access according to your organization's policy.
    4. Select **Review + create** and create the resource.

- [ ] **0.2.3** Set up the chat deployment:

    1. In [Microsoft Foundry](https://ai.azure.com/), open or create a project
       on the resource.
    2. Under **Models + endpoints**, deploy an Azure OpenAI-compatible chat
       model supported in your region, with sufficient quota.
    3. Record the **deployment name**; it can differ from the model name.
    4. Confirm the deployment and API version support chat completions in JSON
       mode with `max_completion_tokens`. Availability varies by region and
       subscription.

- [ ] **0.2.4** Confirm Document Intelligence's **prebuilt-layout** model is
    available. If the chosen Foundry resource doesn't provide it in your
    region, create or select a separate **Document Intelligence** resource in
    the Azure portal.

- [ ] **0.2.5** Collect the endpoints:

    1. On each Azure resource's **Overview** or **Keys and Endpoint** page,
       copy the **endpoint**, not its keys.
    2. Use the resource's base endpoint—not a Foundry project URL containing
       `/api/projects/...` or a complete chat-completions request URL. If one
       resource supplies both capabilities, the two base endpoints may be the same.

- [ ] **0.2.6** Confirm the notebook's Fabric identity has network access and
    data-plane permissions for both services:

    - **Cognitive Services OpenAI User** for model inference.
    - **Cognitive Services User** for Document Intelligence.

    Approved equivalent roles can also work. Ask the resource administrator
    for access if needed; a resource-management Contributor role alone does
    not necessarily grant inference access.

The notebook uses the Fabric notebook identity; it does **not** require API
keys, a client secret or a new service principal. Confirm Azure AI permissions
in your environment.

> **Resource checkpoint:** you know which Fabric capacity to assign to the
> workspace and have an Azure OpenAI-compatible
> deployment, Document Intelligence endpoint and the necessary permissions.

---

## Environment setup

The **workspace** contains the items for the lab. A **Lakehouse** stores
files and queryable tables. This workshop uses two:

- `lh_legal_kg`: document metadata, extracted evidence and noslegal terms.
- `lh_biz`: fictional clients, matters, invoices and a name crosswalk.

### 0.3 Prepare the inputs

The project includes four sample PDFs, a document manifest, fictional
business CSVs and the noslegal taxonomy source files. The notebook processes
the PDFs and creates the seven tables used by the demo.

### 0.4 Create the workspace and Lakehouses

- [ ] **0.4.1** In Fabric, create a workspace or open the one assigned by your
    facilitator. Check that it is assigned to an active Fabric capacity.
- [ ] **0.4.2** Create two Lakehouses with **Lakehouse schemas** enabled:
    `lh_legal_kg` for documents and taxonomy, and `lh_biz` for business data.

### 0.5 Collect the Azure AI settings

The notebook needs four settings. Get these from the resources prepared in
**0.2**; you do not need a local configuration file.

| Notebook setting | Value to collect |
|---|---|
| `AZURE_OPENAI_ENDPOINT` | Azure OpenAI-compatible resource base endpoint. |
| `AZURE_OPENAI_CHAT_DEPLOYMENT` | Chat model deployment name. |
| `AZURE_OPENAI_API_VERSION` | API version supported by the deployment. `2025-04-01-preview` worked in the earlier pilot. |
| `AZURE_DOCINTEL_ENDPOINT` | Document Intelligence resource base endpoint. |

Do not put API keys, access tokens or client secrets in the notebook.

### 0.6 Upload the inputs

- [ ] **0.6.1** In the document Lakehouse (`lh_legal_kg`), create `Files/workshop/input` with
    three subfolders: `documents`, `taxonomy` and `business`.

    ![Lakehouse input folder with business, documents and taxonomy subfolders](./screenshots/0-6-1-lakehouse-input-folders.png)

- [ ] **0.6.2** Upload the files to their matching subfolders:

    | From this project | Files to upload | Lakehouse folder |
    |---|---|---|
    | `data/documents` | All four PDF files | `Files/workshop/input/documents` |
    | `data/inputs` | `documents.csv` | `Files/workshop/input/documents` |
    | `data/inputs` | `clients.csv`, `matters.csv`, `invoices.csv`, `party_client_crosswalk.csv` | `Files/workshop/input/business` |
    | `data/noslegal-taxonomy/v4` | `v4.02_1.0_work_types.csv`, `v4.02_4.0_roles.csv` | `Files/workshop/input/taxonomy` |

### 0.7 Import and configure the notebook

- [ ] **0.7.1** Import [00_ingest_documents.ipynb](./notebooks/00_ingest_documents.ipynb)
    into the workspace and open it.
- [ ] **0.7.2** Attach the document Lakehouse (`lh_legal_kg`) as the notebook's
    default Lakehouse.

    ![Notebook Explorer showing lh_legal_kg as the default Lakehouse](./screenshots/0-7-2-notebook-default-lakehouse.png)

- [ ] **0.7.3** In the configuration cell, set the two Lakehouse names and the
    four Azure AI settings from **0.5**, replacing the example values.
    Leave `RUN_LIVE_EXTRACTION = True` and `ALLOW_OVERWRITE = False`.
- [ ] **0.7.4** Confirm the settings and permissions before the live run;
    Azure AI calls incur charges.

### 0.8 Run ingestion

A live run sends the PDFs to Azure Document Intelligence and Azure OpenAI and
incurs charges. The notebook uses the Fabric notebook identity; Azure AI token
access depends on the notebook identity's permissions.

- [ ] **0.8.1** Run all notebook cells once. The dependency cell installs
    Python packages, and the final cell requests session shutdown.
- [ ] **0.8.2** Check the notebook output and both Lakehouses. Confirm all
    seven tables were written and appear in their Lakehouse SQL endpoints.
    The number of `document_parties` rows can vary with AI extraction.

    ![Successful ingestion output showing all seven tables](./screenshots/0-8-2-ingestion-results.png)

- [ ] **0.8.3** Continue to **Exercise 1**.

#### Notes

- Generated CSVs are staged in `Files/workshop/generated`. Existing tables are
  protected unless overwrite is enabled. Table writes are not a multi-table
  transaction, so a failure can leave earlier tables written.
- The final cell requests session shutdown after a successful run. If an
  earlier cell fails, stop the session manually when finished. In a
  high-concurrency session, the final cell may detach rather than stop the
  shared session.
- If authentication fails, record the error without sharing tokens.
- For an optional input-only check, set `RUN_LIVE_EXTRACTION = False`. This
  still starts a Spark session, but does not call Azure AI or write Lakehouse
  data.

---

## Exercise 1: Import and bind the Ontology

An **Ontology** gives business meaning to data: it describes entities, their
properties, relationships and business language. A **binding** connects an
entity's properties to columns in a source table.

### 1.1 Import the RDF

- [ ] **1.1.1** In the workspace, select **+ New item**, search for **Ontology** and
    create a new, empty Ontology named `onto_legal_workshop`.
- [ ] **1.1.2** Open it and select **Import ontology**.

- [ ] **1.1.3** Browse to [noslegal-workshop.rdf](./ontology/noslegal-workshop.rdf)
    and select **Start import**.

    ![Import ontology dialog with the RDF file selected](./screenshots/1-1-2-import-ontology.png)

- [ ] **1.1.4** Before closing the import summary, download its log. Check for
    **7 entities, 37 properties and 8 relationships** and note anything
    marked **Fixed automatically** or **Not supported**.

    ![Successful ontology import summary showing 52 items](./screenshots/1-1-4-ontology-import-summary.png)

Check the import summary and actual properties: import does not automatically
create data bindings or native Fabric rules, and a preserved status is not a
complete semantic check.

### 1.2 Bind entities and define keys

- [ ] **1.2.1** Select `Document` and open **Bind data**.
- [ ] **1.2.2** Select the `documents` table. Match the existing properties to
    the source columns as shown, without creating duplicates, and save.

    ![Document entity properties mapped to the documents table](./screenshots/1-2-2-document-bindings.png)

- [ ] **1.2.3** In the entity configuration, define and save the listed **Ontology
    key property**.
- [ ] **1.2.4** Check **Configure**: the key and properties should show their
    source columns, not **Unbound**. Confirm the intended Lakehouse table.

    The example shows the `Document` key and mapped `documents` columns;
    verify the Lakehouse separately.

    ![Document entity with key and mapped source columns](./screenshots/1-2-4-document-configuration.png)

- [ ] **1.2.5** Repeat these steps for the other six entities using the
    Lakehouse, table and key in the table below.

| Entity            | Lakehouse       | Table                      | Ontology key property |
| ----------------- | --------------- | -------------------------- | --------------------- |
| Document          | `lh_legal_kg` | `documents`              | `document_id`       |
| PartyRoleEvidence | `lh_legal_kg` | `document_parties`       | `evidence_id`       |
| NoslegalTerm      | `lh_legal_kg` | `noslegal_terms`         | `code`              |
| Client            | `lh_biz`      | `clients`                | `client_id`         |
| Matter            | `lh_biz`      | `matters`                | `matter_id`         |
| Invoice           | `lh_biz`      | `invoices`               | `invoice_id`        |
| PartyClientLink   | `lh_biz`      | `party_client_crosswalk` | `party_name`        |

### 1.3 Bind relationships

The RDF creates relationship types but does not bind their data. The existing
tables can serve as mapping tables; no new mapping tables are needed for the
configurations below.

- [ ] **1.3.1** On the Ontology canvas, open a relationship and turn **Use mapping
    table** on.
- [ ] **1.3.2** The origin and target entity types are already set by the RDF import.
    Select their properties and the mapping table as shown below. The
    **Match with** fields are columns in the selected mapping table.

    ![EvidenceFromDocument relationship mapping example](./screenshots/1-3-2-evidence-from-document.png)

- [ ] **1.3.3** Save. Repeat for all eight relationships.
**Use mapping table: On** for every relationship.

| Relationship name         | Origin entity property | Target entity property | Mapping table                     | Match with origin property | Match with target property |
| ------------------------- | ---------------------- | ---------------------- | --------------------------------- | -------------------------- | -------------------------- |
| `EvidenceFromDocument`  | `evidence_id`        | `document_id`        | `lh_legal_kg.document_parties`  | `evidence_id`            | `document_id`            |
| `EvidenceHasRole`       | `evidence_id`        | `code`               | `lh_legal_kg.document_parties`  | `evidence_id`            | `role_code`              |
| `EvidenceUsesCrosswalk` | `evidence_id`        | `party_name`         | `lh_legal_kg.document_parties`  | `evidence_id`            | `party_name`             |
| `CrosswalkMapsToClient` | `party_name`         | `client_id`          | `lh_biz.party_client_crosswalk` | `party_name`             | `client_id`              |
| `MatterForClient`       | `matter_id`          | `client_id`          | `lh_biz.matters`                | `matter_id`              | `client_id`              |
| `MatterHasWorkType`     | `matter_id`          | `code`               | `lh_biz.matters`                | `matter_id`              | `work_type_code`         |
| `InvoiceForMatter`      | `invoice_id`         | `matter_id`          | `lh_biz.invoices`               | `invoice_id`             | `matter_id`              |
| `TermHasParent`         | `code`               | `code`               | `lh_legal_kg.noslegal_terms`    | `code`                   | `parent_code`            |

### 1.4 Test with the Ontology agent

- [ ] **1.4.1** In the Ontology, open **Ontology agent** and keep it in **Plan mode**.
- [ ] **1.4.2** Ask: 
    > *Which advisers named in the documents are also our
    clients? Show the supporting document and page.*

- [ ] **1.4.3** Inspect **Reasoning** and the answer.

    ![Example Ontology agent reasoning and answer with adviser names and document pages](./screenshots/1-5-2-ontology-agent-answer.png)

> **Ontology checkpoint:** the seven entities and their properties are
> visible, keys and table bindings are configured, and the intended join
> paths are understood. Verify the actual portal results during rehearsal.

---

## Exercise 2: Configure the data agent

A **data agent** uses Ontology context to interpret business language, then
queries the underlying sources. The Ontology itself is not the SQL endpoint.
Fabric may expose its bound sources when the Ontology is added. In the pilot,
both Lakehouses appeared under **Ontology data sources**, and a business-only
question returned results without separately adding a Lakehouse.

### 2.1 Create the agent and test Ontology context

- [ ] **2.1.1** Create a Fabric data agent named
    `agent_legal_workshop`.
- [ ] **2.1.2** In the toolbar, change **Runtime** from **Standard** to **Preview**.
    Microsoft recommends Preview for Ontology context, including cross-source
    questions.
- [ ] **2.1.3** Under **Sources**, select **Add sources** > **Add an ontology**, and
    choose `onto_legal_workshop`. Expand it and inspect any associated
    **Ontology data sources** and entity bindings. 
- [ ] **2.1.4** Ask: 
    > **How much does each client currently owe us?**

    ![Example data agent answer showing client balances](./screenshots/2-1-4-client-balances.png)

    Your results may differ if the data or invoice dates differ.

- [ ] **2.1.5** Ask: 
    > **Which advisers named in the documents are also our clients with unpaid invoices for
    Transaction or M&A work? Show balances and document references.**

    ![Example data agent answer with adviser balances and document references](./screenshots/2-1-5-adviser-balances.png)

    Results may differ with the data and date. A quote matching page text
    does not establish that the attributed role is correct.

### 2.2 Add guidance and test further questions

After recording the initial result, continue:

- [ ] **2.2.1** Add the following guidance to the agent, adapting it to the portal's
    instruction fields:

    > Business relationships and invoice amounts are synthetic. Invoice amounts
    > are stored in GBP pence. Treat document-derived evidence as provisional and cite
    > the document and page. Use the crosswalk for client matches.
    > Do not infer identity from similar names or assert a payment-term
    > breach merely because an invoice is overdue. Exclude invoices issued
    > after the as-of date; an invoice is outstanding if unpaid on that date
    > and overdue only if its due date is earlier. Count each invoice once
    > despite repeated evidence, and include descendant noslegal work types
    > when reporting on a parent category.
    >
- [ ] **2.2.2** After recording the earlier results, select **Clear chat** to
    start a fresh conversation. Then ask: 
    > *What has each client been billed, and how much is unpaid?* 

    ![Example data agent answer showing billed and unpaid amounts in GBP pence](./screenshots/2-2-2-billed-unpaid.png)

    Results may differ with the data and date.

- [ ] **2.2.3** Select **Clear chat**, then ask:

    > Which advisers named in the documents are also our clients?



    ![Example data agent answer matching document advisers to clients](./screenshots/2-2-3-adviser-client-matches.png)

- [ ] **2.2.4** Select **Clear chat**, then ask:

    > Which advisers named in the documents are also our clients with unpaid Transaction or M&A invoices? Show balances and document references.

    ![Example data agent answer with unpaid Transaction and M&A invoices](./screenshots/2-2-4-adviser-unpaid-transactions.png)

    Results may differ with the data and date.

### 2.3 Add a data source instruction

- [ ] **2.3.1** Select **Clear chat**, then ask:

    > Which invoices are high-value?

    Without a defined threshold, the agent may rank invoices or ask for one.

    ![Example answer before defining high-value invoices](./screenshots/2-3-high-value-before.png)

- [ ] **2.3.2** In **Sources**, mount `lh_biz` from the Ontology's associated
    data sources if it is not already mounted. Open its **Data source
    instructions** and add:

    > A high-value invoice has amount_pence >= 2000000 (£20,000 or more).

- [ ] **2.3.3** Select **Clear chat** and ask the same question again. For the
    supplied invoices, the expected answer is **I007 (£90,000)** and
    **I006 (£20,000)**.

    ![Example answer after adding the lh_biz instruction](./screenshots/2-3-high-value-after.png)

---

## Exercise 3: Evaluate agent answers **[TODO]**

Use this question bank when you have time to explore the demo further.
The areas below suggest where Ontology context **may** help; they are not
proof that it improves an answer. Some questions were tested in Exercise 2;
the complete comparison remains open.

Test these questions using a Fabric notebook and the
[Fabric data agent evaluation SDK](https://learn.microsoft.com/en-us/fabric/data-science/evaluate-data-agent).
The evaluation notebook has not yet been created or tested.

For date-sensitive questions, replace `[date]` with an explicit as-of date.
The sample invoices have fixed dates, so check expected amounts for that date.

### Document evidence and provenance

*Potential value: connect a role to its source document and page.*

| ID | Question |
|---|---|
| Q01 | Which organisations are named as advisers in the selected documents, and what roles do the documents attribute to them? Show the document, page and supporting quote. |

### Client billing and dates

*Control: test billing calculations against structured data, including zero balances.*

| ID | Question |
|---|---|
| Q02 | What has each client been billed, and how much is unpaid as of [date]? |

### Matters and work types

*Potential value: connect clients, matters, work classifications and invoices.*

| ID | Question |
|---|---|
| Q09 | Which matters does each client have, and what type of work is each? |
| Q10 | Which matters have unpaid invoices as of [date], and how much is outstanding on each? |
| Q11 | Which Transaction matters have been billed the most, including M&A matters? |
| Q12 | Which matters belong to clients named as advisers in the documents? Show the supporting document and page. |

Q12 links documents and matters through the client; it does not imply the
document describes the fictional matter.

### Connecting documents to business data

*Potential value: use relationships between document evidence, clients, matters and invoices.*

| ID | Question |
|---|---|
| Q03 | Which document-named advisers are also our clients, and what is each client's unpaid balance as of [date]? Show document and page references. |
| Q05 | Which clients with invoices overdue as of [date] are named in the selected documents, and in what role? |
| Q06 | For each client named in the documents, which matters do we handle and how much is outstanding on each as of [date]? |
| Q07 | Which matters classified as M&A have an adviser named in the documents, and what has been billed on each? |

### Taxonomy and terminology

*Potential value: understand work-type hierarchies and alternative terms.*

| ID | Question |
|---|---|
| Q04 | How much has been billed for Transaction matters, including work types underneath Transaction? |
| Q08 | Which document-named advisors are also our clients, and what is each client's unpaid balance as of [date]? Show document and page references. |

Q08 changes **advisers** to **advisors** in Q03; the client set and balances
should be the same. For Q04, the supplied fixture totals **£143,000**,
including Transaction matters and their M&A child type.
