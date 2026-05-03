---
layout: integration
name: Haystack FERPA Filter
description: FERPA-compliant document pre-filter for Haystack RAG pipelines. Enforces identity-scoped access control on retriever results before they reach the LLM context window, with automatic 34 CFR § 99.32 audit logging.
authors:
    - name: Ashutosh Rana
      socials:
        github: ashutoshrana
        linkedin: https://www.linkedin.com/in/ashutoshrana-cloud
pypi: https://pypi.org/project/haystack-ferpa-filter/
repo: https://github.com/ashutoshrana/haystack-ferpa-filter
type: Custom Component
report_issue: https://github.com/ashutoshrana/haystack-ferpa-filter/issues
version: Haystack 2.0
toc: true
---

### Table of Contents

- [Overview](#overview)
- [Installation](#installation)
- [Usage](#usage)
  - [Standalone](#standalone)
  - [In a Pipeline](#in-a-pipeline)
- [License](#license)

## Overview

`haystack-ferpa-filter` provides a FERPA-compliant pre-filter component for Haystack RAG pipelines deployed in higher-education AI systems. It enforces two sequential filtering layers before documents reach the LLM context window:

1. **Identity pre-filter** — removes documents whose `student_id` or `institution_id` metadata does not match the authorized scope
2. **Category authorization** — removes documents not in the authorized category set (e.g. `academic_record`, `financial_aid`, but not `disciplinary`)

Documents without identity metadata — course catalogues, policy handbooks, shared knowledge-base content — pass through unchanged.

Each filter run produces a `FERPADisclosureRecord`: a structured audit entry that satisfies the 34 CFR § 99.32 record-of-disclosures requirement.

| Component | Input | Purpose |
|-----------|-------|---------|
| `FERPAMetadataFilter` | `list[Document]` | Identity-scoped access control with § 99.32 audit logging |

**Regulatory basis:** 34 CFR § 99.31(a)(1) (legitimate educational interest); 34 CFR § 99.32 (record of disclosures)

## Installation

```bash
pip install haystack-ferpa-filter
```

## Usage

### Standalone

```python
from haystack import Document
from haystack_integrations.components.filters.ferpa_filter import FERPAMetadataFilter

ferpa_filter = FERPAMetadataFilter(
    student_id="stu_001",
    institution_id="univ_abc",
    authorized_categories=["academic_record", "financial_aid"],
    requesting_user_id="advisor_007",
    pipeline_context="student_advising_chatbot",
)

docs = [
    Document(
        content="Alice — GPA 3.85",
        meta={"student_id": "stu_001", "institution_id": "univ_abc", "category": "academic_record"},
    ),
    Document(
        content="Bob — GPA 2.9",  # different student — filtered out
        meta={"student_id": "stu_002", "institution_id": "univ_abc", "category": "academic_record"},
    ),
    Document(
        content="Graduation requires 120 credits",  # shared content — passes through
        meta={},
    ),
]

result = ferpa_filter.run(docs)
print(len(result["documents"]))                     # 2 — Alice's record + shared content
print(result["disclosure_record"].to_log_entry())   # § 99.32 audit entry
```

### In a Pipeline

```python
from haystack import Pipeline
from haystack.components.retrievers import InMemoryEmbeddingRetriever
from haystack.document_stores.in_memory import InMemoryDocumentStore
from haystack_integrations.components.filters.ferpa_filter import FERPAMetadataFilter

doc_store = InMemoryDocumentStore()

ferpa_filter = FERPAMetadataFilter(
    student_id="stu_001",
    institution_id="univ_abc",
    authorized_categories=["academic_record", "financial_aid"],
    requesting_user_id="advisor_007",
)

pipeline = Pipeline()
pipeline.add_component("retriever", InMemoryEmbeddingRetriever(doc_store))
pipeline.add_component("ferpa_filter", ferpa_filter)
pipeline.connect("retriever.documents", "ferpa_filter.documents")

# result["ferpa_filter"]["documents"]         — only authorized student records
# result["ferpa_filter"]["disclosure_record"] — § 99.32 audit entry for every run
```

## License

MIT License — see [LICENSE](https://github.com/ashutoshrana/haystack-ferpa-filter/blob/main/LICENSE).
