# Introduction from Chuck's `KAG-DG-Builder.ipynb`
## KAG (Knowledge Augmented Generation) is a framework that enhances traditional RAG systems through several key innovations:

1. Knowledge Representation:
- Uses LLMFriSPG, a knowledge representation framework that bridges text chunks and structured knowledge
- Maintains hierarchy between data, information and knowledge layers
- Supports both schema-free information extraction and schema-constrained expert knowledge

2. Mutual Indexing:
- Creates bidirectional links between graph structures and text chunks
- Combines semantic chunking with information extraction
- Enables cross-document linking through entities and relations

3. Logical Form Solver:
- Breaks down complex queries into executable logical forms
- Integrates multiple types of reasoning:
  - Graph-based reasoning over structured knowledge
  - Text retrieval for unstructured content
  - Mathematical and logical operations
- Uses multi-round reflection to refine answers

4. Knowledge Alignment:
- Enhances both indexing and retrieval through semantic reasoning
- Standardizes knowledge instances and links them to concepts
- Completes semantic relations between concepts
- Reduces misalignment between knowledge granularities

5. Model Capabilities:
- Enhances three core abilities:
  - Natural Language Understanding (NLU)
  - Natural Language Inference (NLI) 
  - Natural Language Generation (NLG)
- Integrates retrieval capabilities for one-pass inference

KAG shows significant improvements over traditional RAG approaches in experimental results, with particular strengths in professional domain applications like e-government and healthcare Q&A where knowledge accuracy and logical reasoning are crucial.

## Structures
### Extraction from Clusters (chunks)
```json
{
    "document_type": "form",
    "layout": {
        "regions": [
            {
                "id": "r1",
                "name": "header",
                "type": "header",
                "order": 1,
                "position": "top of page"
            }
        ],
        "reading_flow": ["r1", "r2"],
        "spatial_relationships": [
            {
                "from_region": "r1",
                "to_region": "r2",
                "relationship": "above"
            },
            {
                "from_region": "r3",
                "to_region": "r4",
                "relationship": "left_of"
            }
        ]
    }
}
```

### Graph
#### Document chunk with relationships
```json
    {
        'id': mk_did('chunk', content['text']),
        'type': content['content_type'],
        'content': content['text'],
        'region_id': content['region_id'],
        'relationships': [
            {'type': r.relationship, 'target': r.to_region}
            for r in rels if r.from_region == content['region_id']
        ]
    }
```

#### Document metadata
```json
    {
        'source': img_name,
        'created': datetime.now().isoformat(),
        'document_type': doc_type,
        'num_regions': len(contents),
        'analysis_version': '1.0',
        'region_ids': [c['region_id'] for c in contents],
        'content_types': list(set(c['content_type'] for c in contents))
    }
```

#### Context
```json
DOCUMENT_CONTEXT = {
    "@vocab": "http://schema.org/",
    "doc": "http://example.org/document#",
    "chunk": "http://example.org/chunk#",
    "id": "@id",
    "type": "@type",
    "relationships": {
        "@id": "chunk:hasRelation",
        "@type": "@id"
    }
}
```

### OCR/Layout
```json
{
  "6": {
    "name": "Cluster 6",
    "text": "Date: 4/16/90\nDate 5/2/90\n,Date,5/2/90\n,Date,5/3/90\n,Date,\n,Date,\n,Date,5/3/90\nDate 5/3/90\nDate 5/3/90",
    "boundingBox": [
      80,
      69,
      623,
      805
    ],
    "key_value_pairs": [
      {
        "key": "Date",
        "value": "5/2/90"
      },
      [
        {
          "key": "Date",
          "value": "5/2/90"
        }
      ],
      [
        {
          "key": "Date",
          "value": "5/3/90"
        }
      ],
      [
        {
          "key": "Date",
          "value": "5/3/90"
        }
      ],
      {
        "key": "Date",
        "value": "5/3/90"
      },
      {
        "key": "Date",
        "value": "5/3/90"
      }
    ]
  }
}
```

## Pydantic structure
### Chunks
```python
#| export
class DocumentChunk(BaseModel):
    id: str  # KAG format: articleID#paraCode#idInPara
    mainText: str
    summary: str
    description: str
    type: str  # Keep for now, will evolve in KGfr
    region_id: str  # Keep for layout tracking
    relationships: List[Dict]
    # KAG required properties
    supporting_chunks: List[str] = Field(default_factory=list)
    belongTo: str  # Basic concept for now
```

```python
DOCUMENT_CONTEXT = {
    "@vocab": "http://schema.org/",
    "doc": "http://example.org/document#",
    "chunk": "http://example.org/chunk#",
    "id": "@id",
    "type": "@type",
    "relationships": {
        "@id": "chunk:hasRelation",
        "@type": "@id"
    }
}

class DocumentGraph(BaseModel):
    id: str
    document_type: str
    chunks: List[DocumentChunk]
    metadata: Dict
    context: Dict = DOCUMENT_CONTEXT
```

## Code
1. `cluster_paragraphs` -> Region `region_id`, `paragraphs`
2. `group_paragraphs_by_cluster` -> Region `mainText `, `boundingBox`, `key_value_pairs`
3. `compute_cluster_relationships` -> Region `relationships`
4. `get_semantic_designation` -> Region `type`
5. `sort_clusters_reading_order` -> Document Metadata `readingOrder`

Region requires: `description `, `belongTo`, `supporting_chunks`, `id`.

Document requires: `chunks`, `metadata`, `context`, `document_type`, `id`.

```json
    "context": {
        "@vocab": "http://schema.org/",
        "doc": "http://example.org/document#",
        "chunk": "http://example.org/chunk#",
        "id": "@id",
        "type": "@type",
        "relationships": {
            "@id": "chunk:hasRelation",
            "@type": "@id"
        }
    }

```

```json
"metadata": {
        "source": "82092117.png",
        "created": "2025-02-22T16:53:01.911217",
        "document_type": "fax cover sheet",
        "num_regions": 7,
        "analysis_version": "1.0",
        "region_ids": [
            "r1",
            "r2",
            "r3",
            "r4",
            "r5",
            "r6",
            "r7"
        ],
        "content_types": [
            "contact information",
            "header",
            "instructions",
            "notice",
            "note",
            "footer"
        ]
    }
```

1. Will add `keyConcepts` to Region.
1. Add `embeddingVector` to Region?