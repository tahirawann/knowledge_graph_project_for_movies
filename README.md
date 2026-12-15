# CineGraph AI — Intelligent Movie Discovery Using Knowledge Graphs and NLP

## Project Overview

CineGraph AI is a Knowledge Graph-based movie discovery system that integrates structured movie metadata with information extracted from unstructured movie plot descriptions. The project aims to improve traditional movie searching by enabling users to discover movies through genres, actors, crew members, keywords, story themes and indirect relationships.

Unlike conventional movie databases that primarily rely on predefined categories, CineGraph AI connects multiple types of information within a unified graph structure, enabling more meaningful, flexible and explainable information retrieval.

## Project Objectives

- Construct a Knowledge Graph using structured movie datasets.
- Integrate movie metadata, cast members, crew members and keywords.
- Extract story themes from unstructured movie plot descriptions.
- Implement single-hop and multi-hop graph queries.
- Combine structured and text-derived knowledge.
- Compare baseline and expanded NLP extraction methods.
- Evaluate the system through automatic and human verification.
- Provide visual representations of graph relationships and query results.

## Dataset

The project uses [The Movies Dataset](https://www.kaggle.com/datasets/rounakbanik/the-movies-dataset), available on Kaggle.

The implementation focuses on a reproducible sample of 1,000 movies and 500 movie plot descriptions.

| Dataset | Purpose |
|---|---|
| movies_metadata.csv | Movie information, genres and plot descriptions |
| credits.csv | Actors, directors, crew members and professional roles |
| keywords.csv | Keywords associated with movies |

## Technologies Used

| Technology | Application |
|---|---|
| Python | Core programming language |
| Pandas | Data cleaning and processing |
| NetworkX | Knowledge Graph construction and traversal |
| spaCy | Natural language processing and sentence segmentation |
| Regular Expressions | Theme and phrase extraction |
| Matplotlib | Graphs and statistical visualizations |
| Google Colab | Development and execution environment |
| ChatGPT | Development and annotation assistance |

## Knowledge Graph Architecture

The Knowledge Graph contains six primary entity types:

- **Movie:** Represents individual movies.
- **Person:** Represents actors, directors and crew members.
- **Genre:** Represents movie categories.
- **Keyword:** Represents descriptive movie keywords.
- **TextPassage:** Represents original movie plot descriptions.
- **Theme:** Represents story concepts extracted from plots.

### Graph Relationships

| Relationship | Source | Target |
|---|---|---|
| HAS_GENRE | Movie | Genre |
| HAS_CAST_MEMBER | Movie | Person |
| HAS_CREW_MEMBER | Movie | Person |
| HAS_KEYWORD | Movie | Keyword |
| HAS_OVERVIEW | Movie | TextPassage |
| SUPPORTS | TextPassage | Theme |

Stable identifiers are used to prevent unnecessary entity duplication and maintain consistency across different datasets. Source information and supporting textual evidence are preserved to ensure traceability.

## Project Methodology

### Task 1 — Structured Knowledge Graph Construction

The first stage focuses on extracting and integrating structured information from the original CSV datasets.

Data cleaning techniques are applied to handle missing values, invalid identifiers and duplicate records. Movies, genres, people and keywords are represented as nodes, while their associations are represented as graph relationships.

The structured graph supports direct and indirect information retrieval through graph traversal and aggregation.

### Task 2 — Knowledge Graph Enrichment Using NLP

The second stage extends the structured Knowledge Graph by extracting story themes from movie plot descriptions.

A rule-based NLP approach is implemented using spaCy and regular expressions. Two extraction methods are compared:

**Baseline Method:** Identifies themes through exact-word matching.

**Expanded Method:** Uses an extended vocabulary of related words and phrases to identify additional expressions of the same theme.

For example, the words revenge, vengeance, avenge and retribution are mapped to a single standardized Revenge theme.

The system supports seven predefined story themes:

- Love
- Friendship
- War
- Revenge
- Survival
- Redemption
- Time Travel

Supporting sentences are preserved as evidence for extracted theme relationships.

## Research Questions

| Question | Description | Technical Approach |
|---|---|---|
| Q1 | Which movies belong to a selected genre? | Single-hop graph traversal |
| Q2 | Which people have worked in multiple movies? | Graph-based aggregation |
| Q3 | Which genres are associated with a selected person? | Multi-hop graph traversal |
| Q4 | Which movies contain a selected story theme? | Rule-based NLP |
| Q5 | Which movies match both a genre and a story theme? | Hybrid knowledge integration |
| Additional Query | Which people worked in movies matching a selected genre and theme? | Multi-domain query composition |

The additional query demonstrates how existing relationships can be combined to answer more complex questions without reconstructing the Knowledge Graph.

## System Workflow

1. Load original movie datasets.
2. Clean and preprocess structured information.
3. Create entities using stable identifiers.
4. Construct the structured Knowledge Graph.
5. Process movie plot descriptions.
6. Extract and standardize story themes.
7. Enrich the Knowledge Graph with text-derived relationships.
8. Execute single-hop and multi-hop queries.
9. Perform automatic and human verification.
10. Generate visualizations, evaluation metrics and reports.

## Human Verification and Evaluation

The project includes automatic and human-based evaluation mechanisms to assess the reliability of the Knowledge Graph and its extracted information.

Structured facts are verified against original dataset records. Extracted story themes are compared with reference annotations to identify correct predictions, incorrect predictions and missing information.

The evaluation framework includes:

- Schema validation
- Source consistency verification
- Human fact verification
- Entity matching evaluation
- Precision
- Recall
- F1-score
- False positive and false negative analysis
- Baseline and expanded method comparison
- Before-and-after enrichment analysis

Human verification helps identify limitations and provides feedback for future improvements. It does not automatically modify or retrain the extraction system.

## Knowledge Graph Statistics

The earlier completed implementation produced the following results:

| Parameter | Value |
|---|---:|
| Movies | 1,000 |
| Analyzed movie plots | 500 |
| Entity types | 6 |
| Relationship types | 6 |
| Structured graph nodes | 22,826 |
| Enriched graph nodes | 23,333 |
| Structured graph relationships | 28,694 |
| Enriched graph relationships | 29,335 |
| Schema violations | 0 |

These statistics represent a recorded implementation run. Exact results may differ if the dataset, preprocessing rules or implementation settings change.

## Key Features

- Intelligent relationship-based movie discovery.
- Integration of structured and unstructured information.
- Explainable theme extraction with supporting textual evidence.
- Single-hop and multi-hop graph queries.
- Genre and theme-based movie filtering.
- Actor and crew relationship analysis.
- Entity normalization and stable identifiers.
- Interactive human verification.
- Graph visualization and statistical analysis.
- Reproducible, lightweight implementation without paid LLM APIs.

## Applications

The proposed system can support several practical applications, including:

- Movie discovery platforms.
- Entertainment information retrieval.
- Content-based movie recommendation systems.
- Film industry relationship analysis.
- Semantic search applications.
- Academic research in Knowledge Graphs and NLP.
- Movie streaming platform search enhancement.

## Role of Artificial Intelligence and LLMs

The project primarily follows a symbolic AI and rule-based NLP approach. ChatGPT was used as an assistant during development, code preparation, documentation and annotation assistance.

No external LLM API, transformer model or deep learning model is required for the implemented extraction pipeline. The actual system performs theme extraction using predefined linguistic rules and regular expression patterns.

This approach makes the system computationally efficient, transparent and reproducible.

## Limitations

- Rule-based NLP may fail to identify indirectly expressed story themes.
- Extraction quality depends on the predefined vocabulary.
- The system depends on the quality and completeness of the original datasets.
- Extracted theme relationships represent candidates and may require human confirmation.
- The current human verification demonstration uses a limited sample.
- The system does not currently provide personalized movie recommendations.

## Future Improvements

Future development may include:

- Integration of transformer-based NLP models.
- LLM-assisted semantic theme extraction.
- Larger independently annotated evaluation datasets.
- Improved entity disambiguation.
- Integration with Neo4j and Cypher queries.
- Interactive web-based movie discovery dashboards.
- Personalized movie recommendation features.
- Expansion to larger movie datasets and additional story themes.

## How to Run the Project

1. Download the required datasets from Kaggle.
2. Open the project notebook in Google Colab.
3. Upload the required CSV files.
4. Install the necessary Python libraries.
5. Execute the notebook cells sequentially.
6. Complete the human verification steps.
7. Review the generated query results, graphs and evaluation metrics.
8. Export the Knowledge Graph and project report.

Required Python libraries:

```bash
pip install pandas networkx spacy matplotlib python-docx
```

## Conclusion

CineGraph AI demonstrates how Knowledge Graphs and Natural Language Processing can be combined to create a more intelligent and explainable movie discovery system.

By integrating structured movie information with story themes extracted from plot descriptions, the project enables users to explore relationships that are difficult to discover through conventional database searches alone.

The project provides a foundation for future semantic search systems, intelligent recommendation platforms and knowledge-driven entertainment applications.

## Author

**Tahir Mehmood Awan**

Master's Student — Intelligent Systems

**Research Areas:** Artificial Intelligence, Knowledge Graphs, Natural Language Processing, Knowledge Representation and Intelligent Information Retrieval.

## Keywords

Knowledge Graph, Artificial Intelligence, NLP, NetworkX, spaCy, Semantic Search, Movie Discovery, Graph Traversal, Entity Extraction, Knowledge Representation, Rule-Based NLP, Python, Information Retrieval.
