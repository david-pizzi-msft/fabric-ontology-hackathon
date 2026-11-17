# Workshop Ontology

Import [noslegal-workshop.rdf](./noslegal-workshop.rdf) into a new, empty
Fabric Ontology. It defines 7 entities, 37 properties and 8 relationship
types, with unprefixed property IRI local names and distinct IRIs for repeated
columns. In the pilot, the four Document properties bound to their source
columns without duplicates. All seven entities and eight relationships now
show as graph-eligible. Two same-Lakehouse graph edges worked in direct
queries, while both tested cross-Lakehouse edges returned an edge-type/access
error. The cause remains under investigation.

The schema models the pilot's business concepts and document evidence.
Noslegal terms are **rows** in the `noslegal_terms` table, not a claim that the
whole noslegal taxonomy has been imported as entity types.

## Import and bind

1. Create an empty Ontology and select **Import ontology**. Choose the RDF file.
2. Before closing the import summary, check and save its log. Confirm that all
   7 entities, 37 properties and 8 relationships appear, and review any
   adjustments or unsupported items.
3. Check that the imported properties have the intended column names, then
   bind `Document` to `documents`. Verify that the imported properties,
   particularly the key, are bound and that no duplicate properties were
   created. Repeat for the other entities, checking each result.

| Entity | Lakehouse | Table | Ontology key property |
|---|---|---|---|
| Document | `lh_legal_kg` | `documents` | `document_id` |
| PartyRoleEvidence | `lh_legal_kg` | `document_parties` | `evidence_id` |
| NoslegalTerm | `lh_legal_kg` | `noslegal_terms` | `code` |
| Client | `lh_biz` | `clients` | `client_id` |
| Matter | `lh_biz` | `matters` | `matter_id` |
| Invoice | `lh_biz` | `invoices` | `invoice_id` |
| PartyClientLink | `lh_biz` | `party_client_crosswalk` | `party_name` |

4. Configure relationship bindings. In the pilot, `EvidenceFromDocument`
   became eligible for graph projection after enabling **Use mapping table**
   and selecting `document_parties` with `evidence_id` for the origin and
   `document_id` for the target. All eight relationships, including the
   cross-Lakehouse relationships, now show as eligible. The tested
   cross-Lakehouse graph edges returned errors; eligibility alone is not
   evidence that a join or graph edge works.
5. Test the Ontology agent as described in the workshop instructions. Business
   rules are optional and are not created by the RDF import.

## Relationship join paths

| Relationship | Source column | Target column |
|---|---|---|
| EvidenceFromDocument | `document_parties.document_id` | `documents.document_id` |
| EvidenceHasRole | `document_parties.role_code` | `noslegal_terms.code` |
| EvidenceUsesCrosswalk | `document_parties.party_name` | `party_client_crosswalk.party_name` |
| CrosswalkMapsToClient | `party_client_crosswalk.client_id` | `clients.client_id` |
| MatterForClient | `matters.client_id` | `clients.client_id` |
| MatterHasWorkType | `matters.work_type_code` | `noslegal_terms.code` |
| InvoiceForMatter | `invoices.matter_id` | `matters.matter_id` |
| TermHasParent | `noslegal_terms.parent_code` | `noslegal_terms.code` |

`EvidenceUsesCrosswalk` and `MatterHasWorkType` cross the two Lakehouses.
`TermHasParent` is a self-relationship. The workshop uses Ontology context
against the underlying sources without materializing a graph.

## Business guidance

- Business records and amounts are synthetic; real organisation names do not
  imply real client relationships.
- Treat extracted evidence as provisional until checked, and use the explicit
  crosswalk for name mappings. Similar names alone do not establish identity.
- As of the chosen date, exclude invoices not yet issued. An invoice is
  outstanding if unpaid on that date and overdue only if its due date is
  earlier than that date. Amounts are GBP pence.
- Deduplicate parties or clients before aggregating invoices when multiple
  evidence rows refer to the same party. Include child work types when
  aggregating a noslegal parent category.
- A missing document or overdue invoice is not, on its own, a legal finding.

An earlier pilot produced 11 extracted evidence rows. Four quotes did not
match an independent local text extraction and another quote omitted its named
party; check extracted claims against the PDF pages.

Do not rewrite a manually bound Fabric Ontology through the definition API
without first verifying that the bindings survive.
