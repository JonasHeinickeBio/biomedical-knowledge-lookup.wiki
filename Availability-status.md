
# Availability status

*Which per-source examples return data, as of the last recorded run.*

> Generated from [`docs/examples/availability-status.md`](https://github.com/JonasHeinickeBio/biomedical-knowledge-lookup/blob/main/docs/examples/availability-status.md). Edit it there; changes made in the wiki are overwritten on the next sync.


Results of running every per-source example on 2026-09-15. The public services change and go down from time to time, so treat this as a snapshot.

> ℹ️ **Note**
>
> This page is generated. To refresh it, run `python docs/examples/scripts/generate_status.py` from the repository root; it also rewrites every `*_example_output.txt` and [`scripts/all_adapters_test_results.json`](https://github.com/JonasHeinickeBio/biomedical-knowledge-lookup/blob/main/docs/examples/scripts/all_adapters_test_results.json).

## Summary

| Status | Sources | Meaning |
| --- | ---: | --- |
| Working | 34 | search and (if the example has one) the details lookup returned data |
| Partial | 0 | only one of search and details returned data |
| No results | 0 | the adapter is available but returned nothing |
| Skipped | 2 | the adapter is not available here (API key or optional extra missing) |
| Timeout | 0 | the example did not finish within the timeout |
| Error | 0 | the example exited with an error |

Examples that need an API key print `SKIPPED` and exit cleanly when the key is not set. See [the examples overview](Examples#api-keys-and-extras) for the keys.

## By source

| Category | Source | Status | Search hits | Details | Needs | Notes |
| --- | --- | --- | ---: | --- | --- | --- |
| Core | [ChEMBL](https://github.com/JonasHeinickeBio/biomedical-knowledge-lookup/blob/main/docs/examples/core/chembl/chembl_example.py) | Working | 5 | found | `[chembl]` extra | Multi-word and target searches (e.g. EGFR) can exceed the 30-second per-source timeout and return nothing; molecule names and ChEMBL IDs are fast. |
| Core | [DisGeNET](https://github.com/JonasHeinickeBio/biomedical-knowledge-lookup/blob/main/docs/examples/core/disgenet/disgenet_example.py) | Working | 5 | n/a | `DISGENET_API_KEY` | Academic DisGeNET accounts only see curated sources; searches can return no associations. |
| Core | [Mondo](https://github.com/JonasHeinickeBio/biomedical-knowledge-lookup/blob/main/docs/examples/core/mondo/mondo_example.py) | Working | 5 | found |  |  |
| Core | [OLS](https://github.com/JonasHeinickeBio/biomedical-knowledge-lookup/blob/main/docs/examples/core/ols/ols_example.py) | Working | 1 | found |  |  |
| Core | [Open Targets](https://github.com/JonasHeinickeBio/biomedical-knowledge-lookup/blob/main/docs/examples/core/opentargets/opentargets_example.py) | Working | 5 | found |  |  |
| Core | [UMLS](https://github.com/JonasHeinickeBio/biomedical-knowledge-lookup/blob/main/docs/examples/core/umls/umls_example.py) | Working | 5 | found | `[umls]` extra and `UMLS_API_KEY` |  |
| Chemicals | [DrugBank](https://github.com/JonasHeinickeBio/biomedical-knowledge-lookup/blob/main/docs/examples/chemicals/drugbank/drugbank_example.py) | Working | 5 | n/a |  | MyChem.info returns names, synonyms and identifiers only (no descriptions); its DrugBank data is licensed CC BY-NC 4.0. |
| Chemicals | [PubChem](https://github.com/JonasHeinickeBio/biomedical-knowledge-lookup/blob/main/docs/examples/chemicals/pubchem/pubchem_example.py) | Working | 1 | found |  |  |
| Chemicals | [UniChem](https://github.com/JonasHeinickeBio/biomedical-knowledge-lookup/blob/main/docs/examples/chemicals/unichem/unichem_example.py) | Working | 1 | found | `[bioservices]` extra |  |
| Phenotypes | [ClinVar](https://github.com/JonasHeinickeBio/biomedical-knowledge-lookup/blob/main/docs/examples/phenotypes/clinvar/clinvar_example.py) | Working | 5 | found |  |  |
| Phenotypes | [Gene Ontology](https://github.com/JonasHeinickeBio/biomedical-knowledge-lookup/blob/main/docs/examples/phenotypes/geneontology/geneontology_example.py) | Working | 5 | found |  |  |
| Phenotypes | [HPO](https://github.com/JonasHeinickeBio/biomedical-knowledge-lookup/blob/main/docs/examples/phenotypes/hpo/hpo_example.py) | Working | 5 | found |  |  |
| Phenotypes | [OMIM](https://github.com/JonasHeinickeBio/biomedical-knowledge-lookup/blob/main/docs/examples/phenotypes/omim/omim_example.py) | Skipped |  |  | `OMIM_API_KEY` |  |
| Phenotypes | [QuickGO](https://github.com/JonasHeinickeBio/biomedical-knowledge-lookup/blob/main/docs/examples/phenotypes/quickgo/quickgo_example.py) | Working | 5 | found | `[bioservices]` extra |  |
| Proteins | [Ensembl](https://github.com/JonasHeinickeBio/biomedical-knowledge-lookup/blob/main/docs/examples/proteins/ensembl/ensembl_example.py) | Working | 1 | found |  | The symbol search is slow (often 30 seconds or more) and sometimes returns nothing; get_concept_details is fast. |
| Proteins | [HGNC](https://github.com/JonasHeinickeBio/biomedical-knowledge-lookup/blob/main/docs/examples/proteins/hgnc/hgnc_example.py) | Working | 5 | found |  |  |
| Proteins | [UniProt](https://github.com/JonasHeinickeBio/biomedical-knowledge-lookup/blob/main/docs/examples/proteins/uniprot/uniprot_example.py) | Working | 3 | found |  |  |
| Pathways | [KEGG](https://github.com/JonasHeinickeBio/biomedical-knowledge-lookup/blob/main/docs/examples/pathways/kegg/kegg_example.py) | Working | 5 | found |  |  |
| Pathways | [Reactome](https://github.com/JonasHeinickeBio/biomedical-knowledge-lookup/blob/main/docs/examples/pathways/reactome/reactome_example.py) | Working | 1 | found |  |  |
| Ontologies | [BioOntology](https://github.com/JonasHeinickeBio/biomedical-knowledge-lookup/blob/main/docs/examples/ontologies/bioontology/bioontology_example.py) | Working | 1 | n/a | `BIOPORTAL_API_KEY` |  |
| Ontologies | [BioPortal](https://github.com/JonasHeinickeBio/biomedical-knowledge-lookup/blob/main/docs/examples/ontologies/bioportal/bioportal_example.py) | Working | 1 | n/a | `BIOPORTAL_API_KEY` |  |
| Ontologies | [EBI OLS](https://github.com/JonasHeinickeBio/biomedical-knowledge-lookup/blob/main/docs/examples/ontologies/ebiols/ebiols_example.py) | Working | 1 | found |  |  |
| Ontologies | [OBO Foundry](https://github.com/JonasHeinickeBio/biomedical-knowledge-lookup/blob/main/docs/examples/ontologies/obofoundry/obofoundry_example.py) | Working | 1 | n/a |  |  |
| Ontologies | [ZOOMA](https://github.com/JonasHeinickeBio/biomedical-knowledge-lookup/blob/main/docs/examples/ontologies/zooma/zooma_example.py) | Working | 1 | n/a |  |  |
| Families | [InterPro](https://github.com/JonasHeinickeBio/biomedical-knowledge-lookup/blob/main/docs/examples/families/interpro/interpro_example.py) | Working | 5 | found |  |  |
| Families | [PDB](https://github.com/JonasHeinickeBio/biomedical-knowledge-lookup/blob/main/docs/examples/families/pdb/pdb_example.py) | Working | 5 | found |  |  |
| Families | [Pfam](https://github.com/JonasHeinickeBio/biomedical-knowledge-lookup/blob/main/docs/examples/families/pfam/pfam_example.py) | Working | 5 | found |  |  |
| Families | [STRING](https://github.com/JonasHeinickeBio/biomedical-knowledge-lookup/blob/main/docs/examples/families/string/string_example.py) | Working | 1 | n/a |  |  |
| Literature | [Europe PMC](https://github.com/JonasHeinickeBio/biomedical-knowledge-lookup/blob/main/docs/examples/literature/europepmc/europepmc_example.py) | Working | 5 | found |  |  |
| Literature | [NCBI E-utilities](https://github.com/JonasHeinickeBio/biomedical-knowledge-lookup/blob/main/docs/examples/literature/eutils/eutils_example.py) | Working | 5 | found | `[bioservices]` extra |  |
| Other | [BioLinker](https://github.com/JonasHeinickeBio/biomedical-knowledge-lookup/blob/main/docs/examples/other/biolinker/biolinker_example.py) | Working | 1 | n/a |  |  |
| Other | [COSMIC](https://github.com/JonasHeinickeBio/biomedical-knowledge-lookup/blob/main/docs/examples/other/cosmic/cosmic_example.py) | Skipped |  | n/a | COSMIC account credentials in `COSMIC_API_KEY` | COSMIC offers no query API (only credential-gated file downloads); the REST endpoint answers 404 even with credentials, so no results are returned. |
| Other | [DBpedia](https://github.com/JonasHeinickeBio/biomedical-knowledge-lookup/blob/main/docs/examples/other/dbpedia/dbpedia_example.py) | Working | 1 | found |  |  |
| Other | [OxO](https://github.com/JonasHeinickeBio/biomedical-knowledge-lookup/blob/main/docs/examples/other/oxo/oxo_example.py) | Working | 1 | found |  |  |
| Other | [Tyto](https://github.com/JonasHeinickeBio/biomedical-knowledge-lookup/blob/main/docs/examples/other/tyto/tyto_example.py) | Working | 1 | found | `[tyto]` extra | Search matches exact labels only; a label that is ambiguous within an ontology is skipped, and tyto logs an error for it. |
| Other | [Wikidata](https://github.com/JonasHeinickeBio/biomedical-knowledge-lookup/blob/main/docs/examples/other/wikidata/wikidata_example.py) | Working | 2 | found |  |  |
