# Legal documents and business data with Fabric Ontology

This project is a draft hackathon demo for a fictional law firm. It connects
information from legal documents with fictional client, matter and invoice
data, then tests whether Microsoft Fabric Ontology helps a data agent answer
questions about them.

For example:

> Which advisers named in the documents are also our clients, and what is
> each client's unpaid balance?

Answering this requires more than finding a name in a PDF: we need evidence
of the person's or organisation's role, a match to a client, and the
right invoices and dates. The demo uses a small selection of the
[noslegal taxonomy](https://www.noslegal.org/resources/the-taxonomy/) to
describe roles and types of legal work.

**This is a pilot, not legal or financial advice.** Client relationships,
matters and invoice amounts are fictional, even where organisation names
are real. Extracted document claims and name matches must be reviewed before
they are presented as facts.

## What we want to demonstrate

The workshop starts with questions, then builds the data and model needed to
answer them. We want to see:

- Whether document evidence can be connected to the right fictional clients,
  matters and invoices across two Lakehouses.
- Whether Ontology context improves a Fabric data agent's answers compared
  with the same data and instructions without that context.
- Whether a data source instruction helps the agent interpret a business term.

These are **experiments**, not established outcomes. We will compare results
with reference calculations, inspect generated queries and record failures
as well as successes.

## How it fits together

The [Fabric notebook](./notebooks/00_ingest_documents.ipynb) reads the project
inputs from `lh_legal_kg`, processes the documents and taxonomy, and loads
tables into two Lakehouses:

![Fabric ingestion pipeline from project files to Lakehouse tables, with Azure AI services below the notebook](./diagrams/ingestion-pipeline.svg)

1. **Upload the inputs.** Place the sample PDFs and document manifest in
   `lh_legal_kg/Files/workshop/input/documents`, the noslegal work-type and
   role CSVs in `taxonomy`, and the fictional client, matter, invoice and
   crosswalk CSVs in `business`.
2. **Check and prepare.** The notebook checks input files, PDF hashes,
   schemas and references. It selects the configured noslegal terms and
   their ancestors; the complete taxonomy is not loaded. Selected role
   definitions guide document extraction.
3. **Extract evidence.** Azure Document Intelligence extracts text from each
   PDF page. Azure OpenAI uses that text and the selected roles to identify
   candidate organisations, roles and supporting quotes. The notebook checks
   quotes against extracted page text and records document and page references.
   A text match does not prove that the role is correct.
4. **Stage and load.** The notebook stages generated and input CSVs under
   `Files/workshop/generated`, validates them, and writes Delta tables:
   documents, evidence and taxonomy to `lh_legal_kg`; clients, matters,
   invoices and the crosswalk to `lh_biz`. The crosswalk maps document-side
   names to fictional clients; similar names alone do not prove identity.
5. **Connect and query.** Import the RDF Ontology, bind its entities and
   relationships to the tables, then add it as context to a Fabric data
   agent. The Ontology supplies business meaning; the agent queries the
   underlying sources. No graph materialization is required for this workflow.

The notebook uses the Fabric notebook identity to call Azure AI; the live
run incurs charges. Table writes are not a single transaction, and existing
tables are protected unless overwrite is explicitly enabled. See the
[lab instructions](./hackathon-instructions.md) for setup and execution.

## What we create and use

| Component | Purpose | How it is prepared |
|---|---|---|
| Sample PDFs | Source document metadata and role evidence | Upload the four PDFs and process them with the Fabric ingestion notebook. |
| noslegal terms | A small vocabulary of roles and work types, including hierarchy and synonyms | Load the selected v4.02 terms as rows in `noslegal_terms`; the full taxonomy is not imported. |
| `lh_legal_kg` | Document metadata, evidence and taxonomy terms | Create three Delta tables with the ingestion notebook. |
| `lh_biz` | Fictional clients, matters, invoices and name crosswalk | Create four Delta tables with the same notebook. |
| Fabric Ontology | Describe seven entity types and eight relationships, with properties, descriptions and synonyms | Import the RDF into a new empty Ontology; configure keys, entity bindings and relationship mappings in Fabric. |
| Data source instruction | Define high-value invoices for the data agent | Configure the `lh_biz` source in the data agent and compare answers. |
| Fabric data agent | Ask questions in natural language and inspect its queries | Add the Ontology as context; test its associated sources, then compare configurations. |

No separate application is required for the initial demo.

## The Ontology

The Ontology is the business map for the demo. An **entity type** describes
a kind of thing, such as a document or an invoice; its **properties** describe
that thing, and a **key** identifies an instance. A **relationship type**
describes how two entity types connect. Data bindings connect those
definitions to the Lakehouse tables.

The canvas below shows the seven entity types and eight relationship types.
It is a view of the **model**, not proof that agent queries have been validated.

![Fabric Ontology canvas showing the seven entities and their relationships](./ontology/ontology-canvas.png)

The project defines the schema in [the RDF](./ontology/noslegal-workshop.rdf).
Importing it creates the entity and relationship definitions; it does not
load their rows or configure the Lakehouse bindings. After loading the CSVs,
we bind each entity to its table, select its key and configure the
relationship mappings in Fabric.

### Entities and their sources

| Entity | What it represents | Source and key | Example properties |
|---|---|---|---|
| `Document` | A source PDF that can be cited. | `lh_legal_kg.documents`; `document_id` | Filename, page count, file hash. |
| `PartyRoleEvidence` | One evidence item connecting a named party to a candidate role in a document. | `lh_legal_kg.document_parties`; `evidence_id` | Party name, role code, document ID, page, quote and page-text check. |
| `NoslegalTerm` | A selected noslegal role or work type, or one of its ancestors. | `lh_legal_kg.noslegal_terms`; `code` | Name, facet, parent code, definition and synonyms. |
| `PartyClientLink` | A mapping from a name found in documents to a fictional client. | `lh_biz.party_client_crosswalk`; `party_name` | Client ID and match basis. |
| `Client` | A fictional client of the law firm. | `lh_biz.clients`; `client_id` | Client name. |
| `Matter` | A fictional piece of legal work for a client. | `lh_biz.matters`; `matter_id` | Client ID, matter name and noslegal work-type code. |
| `Invoice` | A fictional bill for a matter. | `lh_biz.invoices`; `invoice_id` | Amount in GBP pence, issue date, due date and payment date. |

Document metadata and evidence come from the Fabric ingestion notebook.
The business tables are synthetic fixtures. The
`NoslegalTerm` rows are a selected subset of noslegal v4.02, including
ancestors and synonyms; they do not represent the entire taxonomy. A term
provides a classification, not proof that a document supports it.

### Relationships

Each arrow on the canvas is a **relationship type**. Its direction is the
defined origin-to-target direction below; a path can be explored in the
opposite direction where supported.

| Relationship | Direction | Meaning |
|---|---|---|
| `EvidenceFromDocument` | `PartyRoleEvidence` → `Document` | The evidence refers to its source document. |
| `EvidenceHasRole` | `PartyRoleEvidence` → `NoslegalTerm` | The evidence has a candidate noslegal role, such as Adviser. |
| `EvidenceUsesCrosswalk` | `PartyRoleEvidence` → `PartyClientLink` | The document-side party name matches a crosswalk entry. |
| `CrosswalkMapsToClient` | `PartyClientLink` → `Client` | The crosswalk entry identifies a fictional client. |
| `MatterForClient` | `Matter` → `Client` | The matter belongs to a client. |
| `MatterHasWorkType` | `Matter` → `NoslegalTerm` | The matter has a noslegal work-type classification. |
| `InvoiceForMatter` | `Invoice` → `Matter` | The invoice belongs to a matter. |
| `TermHasParent` | `NoslegalTerm` → `NoslegalTerm` | A taxonomy term has a broader parent term, for example M&A under Transaction. |

`EvidenceUsesCrosswalk` and `MatterHasWorkType` connect entities in different
Lakehouses. The mapping-table settings for all eight relationships are in
the [lab instructions](./hackathon-instructions.md).

### Example: from document evidence to unpaid invoices

For the question at the top of this README, the intended route is:

1. Find `PartyRoleEvidence` for an adviser and follow `EvidenceFromDocument`
   to cite the document and page. Label unreviewed evidence provisional.
2. Follow `EvidenceUsesCrosswalk` to a `PartyClientLink`, then
   `CrosswalkMapsToClient` to the fictional client.
3. Find that client's matters via `MatterForClient` and their invoices via
   `InvoiceForMatter`, traversing those two relationships in reverse.
4. For the requested as-of date, exclude invoices not yet issued and count
   each invoice only once. An invoice is outstanding if its payment date is
   empty or later than that date.

The Ontology-context data agent returned this kind of cross-source answer in
pilot tests. The link to a client does not by itself prove that a document
describes any particular fictional matter.

## Get started

Follow the [hackathon instructions](./hackathon-instructions.md) to prepare
the resources, run ingestion, build the Ontology and test the data agent.
The notebook generates document evidence when run; it is not included as
precomputed data.

Exercise 3 groups questions for a future evaluation using the
[Fabric data agent evaluation SDK](https://learn.microsoft.com/en-us/fabric/data-science/evaluate-data-agent).
The evaluation notebook has not yet been created or tested.
