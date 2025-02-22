# Leveraging Document Layout for Semantic Chunking & Data Extraction

Modern documents mix complex layouts with diverse content types. By using both geometric and logical information, you can segment documents into semantically meaningful chunks, which improves data extraction accuracy.

## Key Concepts

- **Geometric Roles:**  
  - Information about spatial position (e.g., bounding boxes for paragraphs, tables, figures).
  
- **Logical Roles:**  
  - Structural cues (e.g., headings, titles, footers) that indicate section boundaries.
  
- **Key-Value Pairs:**  
  - Structured data found in forms that link labels (keys) with values.

## How Layout Aids Extraction

- **Proximity & Alignment:**  
  Spatially adjacent and aligned elements are likely related.
  
- **Logical Boundaries:**  
  Headings and titles naturally delimit sections.
  
- **Enhanced Merging:**  
  Combining geometric and logical cues helps merge key-value pairs and group related elements (e.g., merging tables with embedded key-pairs).

## Workflow Overview

1. **OCR & Layout Extraction:**  
   Use an OCR engine (e.g., Azure OCR) to obtain text along with bounding boxes/polygons and logical roles.

2. **Preprocessing:**  
   Normalize and convert polygon data; extract elements from keys such as `pages`, `paragraphs`, `tables`, `keyValuePairs`, and `sections`.

3. **Semantic Chunking:**  
   - Group content using headings and spatial proximity.
   - Merge key-value pairs by combining text and bounding boxes.
   
4. **Downstream Processing:**  
   Process each semantic chunk using NLP (e.g., summarization, entity extraction) with improved context from layout data.

## Benefits

- **Higher Accuracy:**  
  Combining text with layout cues improves data extraction.
- **Better Context:**  
  Semantic chunks align with the document’s visual structure.
- **Modular & Extensible:**  
  Easily adapt to various document formats and content types.

---
# Experiments
## Experiment 1: Using LLMs (Chuck's `Funsd_Lexical_Graph.ipynb` gist)
Output from Agent using the following prompt,

```python
LAYOUT_PROMPT = """Analyze this document's layout structure following these specific steps.

<instructions>
1. First analyze the visual structure and spatial relationships
2. Then identify the logical reading order
3. Finally return a JSON structure describing the complete layout
</instructions>

<example>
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
            }
        ]
    }
}
</example>

Return ONLY the JSON structure with no additional text."""
```

```text
{'regions': [{'id': 'r1',
   'name': 'header_text',
   'type': 'header',
   'order': 1,
   'position': 'top center of page',
   'bounds': '',
   'explanation_of_decision': "The header 'FINAL REPORT AMENDMENT' is at the top and centered.",
   'decision_text': 'FINAL REPORT AMENDMENT',
   'next_regions': [],
   'contains': []},
  {'id': 'r2',
   'name': 'study_information',
   'type': 'information',
   'order': 2,
   'position': 'below header',
   'bounds': '',
   'explanation_of_decision': 'Contains details about the study, immediately under the header.',
   'decision_text': 'Study Name Acute Toxicity of Reference Cigarette Smoke ...',
   'next_regions': [],
   'contains': []},
  {'id': 'r3',
   'name': 'reason_for_amendment',
   'type': 'paragraph',
   'order': 3,
   'position': 'below study information',
   'bounds': '',
   'explanation_of_decision': 'A section detailing the reason for the amendment follows the study information.',
   'decision_text': 'Reason for the Amendment...',
   'next_regions': [],
   'contains': []},
  {'id': 'r4',
   'name': 'amendment_details',
   'type': 'paragraph',
   'order': 4,
   'position': 'below reason for amendment',
   'bounds': '',
   'explanation_of_decision': 'Details about the amendment are provided under the reason for the amendment paragraph.',
   'decision_text': 'Amendment (Attach additional sheets as necessary)...',
   'next_regions': [],
   'contains': []},
  {'id': 'r5',
   'name': 'approvals_section',
   'type': 'table',
   'order': 5,
   'position': 'below amendment details',
   'bounds': '',
   'explanation_of_decision': 'The section containing approvals and signatures is at the bottom.',
   'decision_text': 'APPROVALS ACCEPT/REJECT...',
   'next_regions': [],
   'contains': []},
  {'id': 'r6',
   'name': 'received_by',
   'type': 'footer',
   'order': 6,
   'position': 'bottom of page',
   'bounds': '',
   'explanation_of_decision': 'Footer at the very bottom indicating received by information.',
   'decision_text': 'Received by REGULATORY AFFAIRS...',
   'next_regions': [],
   'contains': []}],
 'reading_flow': [],
```

## Experiment 2: Using LLMs to find region bounding boxes
Location of bounding boxes based on output from the following prompt,

```python
LAYOUT_PROMPT = """Analyze this document's layout structure following these specific steps.

<instructions>
1. First analyze the visual structure and spatial relationships
2. Then add an explanation for your reasoning for each region in the field "explanation_of_decision"
3. Then identify any text that you used for your reasoning  in the field "decision_text"
3. Then identify the logical reading order
4. Finally return a JSON structure describing the complete layout
</instructions>

<example>
{
    "document_type": "form",
    "layout": {
        "regions": [
            {
                "id": "r1",
                "name": "header",
                "type": "header",
                "order": 1,
                "position": "top of page",
                "reading_flow": ["r1", "r2"],
                "explanation_of_decision": "At top of page",
                "spatial_relationships": [
                    {
                        "from_region": "r1",
                        "to_region": "r2",
                        "relationship": "above"
                    }
                ]
    }
}
</example>

Return ONLY the JSON structure with no additional text."""
```

![image](https://github.com/user-attachments/assets/14afb71f-9bdb-49d8-b94a-054560a578e5)
