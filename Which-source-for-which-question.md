
# Which source for which question

*Which of the 106 sources to use for which question, what each one gives back, and which need a key, a download or a licence.*

> Generated from [`docs/guides/choosing-sources.md`](https://github.com/JonasHeinickeBio/biomedical-knowledge-lookup/blob/main/docs/guides/choosing-sources.md). Edit it there; changes made in the wiki are overwritten on the next sync.


There are 106 adapters, and no single one answers everything. This page starts from the **question** you have and points to the sources that answer it. The examples use ME/CFS and Long COVID because that is the research the library grew out of, but the pattern is the same for any disease area.

> ℹ️ **Note**
>
> Every number on this page was measured against the live APIs; see [What each source returns](What-each-source-returns) for the evidence and the raw field names.

## By question

### "I have a name; what are its codes?"

| Need | Use | Example result |
|---|---|---|
| a MeSH heading and tree | [MeSH](Source-MeSH) | "chronic fatigue syndrome" gives `D015673` with 35 allowed qualifiers |
| a UMLS CUI and its cross-references | [MedGen](Source-MedGen), [UMLS](Source-UMLS) (key) | `C0015674` with 7 cross-references |
| an NCI Thesaurus concept | [NCI EVS](Source-NCI-Thesaurus-EVS) | "fatigue" gives `NCIT:C3036` with 29 mappings and 134 relations |
| ICD-10-CM codes | [Clinical Tables](Source-NLM-Clinical-Tables) | `R53.83` "Other fatigue" |
| SNOMED CT, LOINC or any FHIR code system | [FHIR terminology server](Source-FHIR-terminology-server) | `snomed\|84229001` Fatigue (tx.fhir.org) |
| German ICD-10-GM, ICD-11, LOINC with the official sources | [ICD-10-GM](Source-ICD-10-GM), [ICD-11](Source-WHO-ICD-11), [LOINC](Source-LOINC) | need a file or free account |
| every equivalent identifier at once | [Node Normalizer](Source-NCATS-Node-Normalizer-and-Name-Resolver), [OxO](Source-OxO) | 13 equivalent identifiers for "diabetes mellitus" |
| drug classes (ATC) | [RxClass](Source-RxClass-ATC) | aspirin: 6 classification mappings |

### "What phenotypes, genes and diseases belong together?"

| Need | Use |
|---|---|
| disease to phenotype with frequencies | [HPO annotations](Source-HPO-annotations-phenotype.hpoa) (50 edges for Marfan), [Orphanet](Source-Orphanet) (60) |
| gene-disease evidence | [Open Targets](Source-Open-Targets), [DisGeNET](Source-DisGeNET) (key), [GenCC](Source-GenCC), [ClinGen](Source-ClinGen), [PanelApp](Source-PanelApp) |
| a graph across genes, diseases and phenotypes | [Monarch](Source-Monarch-Initiative) (30 edges for BRCA1) |
| GWAS hits for a trait | [GWAS Catalog](Source-GWAS-Catalog): ME/CFS resolves to `MONDO:0005404` |
| plain-language health information | [MedlinePlus](Source-MedlinePlus) |

> ⚠️ **Warning**
>
> ME/CFS is **not** in `phenotype.hpoa`, so [HPO annotations](Source-HPO-annotations-phenotype.hpoa) is shown with a rare disease in the coverage tables. Use Monarch, MedGen or GWAS Catalog for ME/CFS itself.

### "Tell me about this gene or variant"

| Need | Use |
|---|---|
| the canonical symbol and IDs | [HGNC](Source-HGNC), [NCBI Gene](Source-NCBI-Gene) (53 edges, 5 mappings), [MyGene.info](Source-MyGene.info) (25 mappings) |
| cross-references to everything | [Ensembl](Source-Ensembl): 90 mappings for BRCA1 |
| where it is expressed | [GTEx](Source-GTEx), [Human Protein Atlas](Source-Human-Protein-Atlas) |
| variants and frequencies | [ClinVar](Source-ClinVar), [dbSNP](Source-dbSNP) (22 mappings for `rs1801133`), [gnomAD](Source-gnomAD) |
| model organisms | [IMPC](Source-IMPC), [Alliance of Genome Resources](Source-Alliance-of-Genome-Resources) (32 edges) |
| what it does | [Gene Ontology](Source-Gene-Ontology), [Reactome](Source-Reactome), [KEGG](Source-KEGG), [Enrichr](Source-Enrichr) |
| the protein | [UniProt](Source-UniProt), [AlphaFold DB](Source-AlphaFold-DB), [STRING](Source-STRING), [IntAct](Source-IntAct) (25 edges, 59 mappings) |

### "What do we know about this drug?"

| Need | Use |
|---|---|
| names, ingredients and brands | [RxNorm](Source-RxNorm): 76 relations for aspirin |
| indications, warnings, adverse reactions on the label | [openFDA drug labels](Source-openFDA-drug-labels-DailyMed) |
| reported adverse events | [openFDA events (FAERS)](Source-openFDA-adverse-events-FAERS), [SIDER](Source-SIDER), [OFFSIDES](Source-OFFSIDES) |
| targets and interactions | [ChEMBL](Source-ChEMBL), [DGIdb](Source-DGIdb), [ClinPGx](Source-ClinPGx-PharmGKB) |
| chemical-gene-disease links | [CTD](Source-CTD) |

### "Which metabolites and studies exist?"

[MetaboLights](Source-MetaboLights) returns the study *Metabolic profiling reveals anomalous energy metabolism and oxidative stress pathways* for "chronic fatigue" with 41 measured compounds. [Metabolomics Workbench](Source-Metabolomics-Workbench) resolves "lactate" to RefMet names and 50 related records. [ChEBI](Source-ChEBI), [LIPID MAPS](Source-LIPID-MAPS) and [Rhea](Source-Rhea) give structures, lipid classes and reactions.

### "Which public datasets exist?"

[GEO](Source-GEO) (53 relations for the ME/CFS query), [OmicsDI](Source-OmicsDI), [BioStudies](Source-BioStudies-ArrayExpress), [PRIDE](Source-PRIDE) and [Zenodo](Source-Zenodo) return accessions (`GSE...`, `PXD...`, `E-GEOD-...`), titles and links. OmicsDI spans several repositories at once; start there.

### "Which papers, trials and grants?"

| Need | Use |
|---|---|
| general literature | [Europe PMC](Source-Europe-PMC), [OpenAlex](Source-OpenAlex) (25 cites, 25 cited-by), [Semantic Scholar](Source-Semantic-Scholar) (free key advised) |
| Long COVID specifically | [LitCovid](Source-LitCovid), [bioRxiv / medRxiv](Source-bioRxiv-medRxiv) |
| text-mined genes, diseases, chemicals | [PubTator 3](Source-PubTator-3), [SemMedDB](Source-SemMedDB) (local database) |
| citation links and open access | [OpenCitations](Source-OpenCitations) (114 links for one paper), [Crossref](Source-Crossref), [Unpaywall](Source-Unpaywall) (DOI only) |
| trials | [ClinicalTrials.gov](Source-ClinicalTrials.gov), [ISRCTN](Source-ISRCTN-registry) |
| funded projects | [NIH RePORTER](Source-NIH-RePORTER): 61 relations for "myalgic encephalomyelitis" |

### "Which immune cells and epitopes?"

[Cell Ontology](Source-Cell-Ontology) gives cell types with parents and children, [CELLxGENE](Source-CZ-CELLxGENE) links them to single-cell datasets, [CellMarker](Source-CellMarker) to marker genes (you supply the file), and [IEDB](Source-IEDB) holds epitopes and assays.

## What you need before a source works

Most sources need nothing. The ones that do:

| Needs | Sources |
|---|---|
| **A free key** | [BioPortal](Source-BioPortal) and [BioOntology](Source-BioOntology) (`BIOPORTAL_API_KEY`), [UMLS](Source-UMLS) (`UMLS_API_KEY` and the `[umls]` extra), [DisGeNET](Source-DisGeNET) (`DISGENET_API_KEY`), [OMIM](Source-OMIM) (`OMIM_API_KEY`), [Semantic Scholar](Source-Semantic-Scholar) (optional, lifts the rate limit) |
| **A free account** | [WHO ICD-11](Source-WHO-ICD-11) (`ICD11_CLIENT_ID`/`SECRET`), [LOINC](Source-LOINC) (`LOINC_USERNAME`/`PASSWORD`) |
| **A contact e-mail you choose** | [Unpaywall](Source-Unpaywall) (`UNPAYWALL_EMAIL`) |
| **A pip extra** | `[chembl]` ChEMBL, `[bioservices]` UniChem, QuickGO and NCBI E-utilities, `[tyto]` Tyto |
| **An opt-in download** | [HPO annotations](Source-HPO-annotations-phenotype.hpoa) (~36 MB), [SIDER](Source-SIDER) (~5.5 MB), [OFFSIDES](Source-OFFSIDES) (~69 MB), [CTD](Source-CTD) (~220 MB), [ClinGen](Source-ClinGen) (~1.4 MB), [GenCC](Source-GenCC) (~28 MB): set `<NAME>_DOWNLOAD=1`, or `KNOWLEDGE_LOOKUP_ALLOW_DOWNLOADS=1` for all |
| **A file you provide** | [ICD-10-GM](Source-ICD-10-GM) (`ICD10GM_CLAML_PATH`), [CellMarker](Source-CellMarker) (`CELLMARKER_PATH`), [SemMedDB](Source-SemMedDB) (`SEMMEDDB_PATH`, built with `knowledge-lookup semmeddb-build`) |

> ✅ **Tip**
>
> Nothing is downloaded unless you ask for it. A dataset-backed source reports itself unavailable until you opt in, and `knowledge-lookup check <SOURCE>` tells you which variable to set.

## Terms of use worth knowing

The library does not change a source's licence; you still have to follow it.

* **Non-commercial or restricted:** [CTD](Source-CTD) (non-commercial), [PanelApp](Source-PanelApp) (terms exclude commercial and diagnostic use), [NCI EVS](Source-NCI-Thesaurus-EVS) (NCIM, SNOMED CT and MedDRA texts), [SNOMED CT](Source-SNOMED-CT-Snowstorm) (national licence; the public server is for light use), [UMLS](Source-UMLS) (UMLS licence) and [SemMedDB](Source-SemMedDB) (UMLS licence).
* **Share-alike or attribution:** [SIDER](Source-SIDER) (CC BY-SA 4.0, frozen in 2016), [ClinPGx](Source-ClinPGx-PharmGKB) (CC BY-SA), [Human Protein Atlas](Source-Human-Protein-Atlas) (CC BY 4.0).
* **Your data leaves your machine:** [Enrichr](Source-Enrichr) uploads the gene list to maayanlab.cloud, which stores it. Do not send identifiable or unpublished data.
* **Daily budgets without a key:** [openFDA](Source-openFDA-drug-labels-DailyMed) allows about 1,000 requests per day; [Semantic Scholar](Source-Semantic-Scholar) rate-limits keyless search heavily.

Each adapter page has a "Rate limits and licence" section with the details.

## Combining sources

`CentralKnowledgeLookup` searches several sources in parallel and merges the answers. Pick sources by role rather than using all of them:

```python
import asyncio

from knowledge_lookup import CentralKnowledgeLookup, KnowledgeSource, LookupConfig

SOURCES = [
    KnowledgeSource.MESH,        # heading and tree
    KnowledgeSource.MEDGEN,      # UMLS CUI and cross-references
    KnowledgeSource.NCIEVS,      # NCIt concept with many mappings
    KnowledgeSource.CLINICALTABLES,  # ICD-10-CM
]


async def main() -> None:
    lookup = CentralKnowledgeLookup(LookupConfig(enabled_sources=SOURCES))
    try:
        result = await lookup.search_concepts("chronic fatigue syndrome", max_results=8)
        for concept in result.concepts:
            print(concept.primary_id, concept.primary_label, concept.sources)
        print("errors:", result.errors)
    finally:
        await lookup.close()


asyncio.run(main())
```

Always set `enabled_sources`. Creating all 106 adapters is slow, and `get_concept_details` without `source=` asks every one of them. See [Searching concepts](Searching-concepts) and [Multi-source annotation](Multi-source-annotation).
