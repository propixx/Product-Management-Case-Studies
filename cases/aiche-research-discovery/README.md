# AIChE Research Discovery Platform

Independent product case study extending the existing [AIChE research-analysis project](https://github.com/propixx/AICHE_LLM).

## 1. Objective

Help chemical-engineering researchers move from a broad topic to a traceable, organized set of relevant conference papers without repeatedly searching disconnected tools.

## 2. Evidence status

The linked project establishes access to structured AIChE titles, abstracts, and affiliations. The user problems below are product hypotheses until validated through researcher interviews and task observation.

## 3. Target users and jobs-to-be-done

| User | Job-to-be-done | Current friction hypothesis |
|---|---|---|
| New researcher | Build an initial reading list | Does not know the right terminology or authors |
| Graduate researcher | Track a narrow topic | Repeats searches and manually removes duplicates |
| Faculty member | Understand field movement | Needs longitudinal topic and affiliation views |

## 4. Proposed journey

1. Enter a question, topic, author, or institution.
2. Review ranked papers with highlighted evidence.
3. Filter by year, topic, institution, and geography.
4. Compare abstracts and save papers into a collection.
5. Ask a collection-level question with citations.
6. Export the collection and revisit saved searches.

## 5. MVP requirements

- Search across title, abstract, author, affiliation, and topic.
- Results that expose why each paper matched the query.
- Collections with notes, tags, and duplicate prevention.
- Trend explorer for topic frequency and affiliation participation.
- Citation-grounded answers restricted to selected records.
- Exportable bibliography and evidence table.

## 6. Prioritization

Scores are directional assumptions on a 1–5 scale and must be recalibrated after discovery.

| Feature | Reach | Impact | Confidence | Effort | Priority rationale |
|---|---:|---:|---:|---:|---|
| Structured search and filters | 5 | 5 | 4 | 2 | Core discovery job |
| Collections and notes | 4 | 4 | 4 | 2 | Makes discovery reusable |
| Evidence-highlighted results | 4 | 5 | 3 | 3 | Builds trust in ranking |
| Trend explorer | 3 | 4 | 4 | 3 | Uses existing structured data |
| Citation-grounded Q&A | 4 | 4 | 3 | 5 | Valuable but costlier and riskier |

## 7. Metrics

- North-star candidate: weekly successful research sessions.
- Activation: user completes a search and saves at least one relevant paper.
- Search success: sessions ending in a save, export, or full-text follow-up.
- Depth: papers compared and collections revisited.
- Retention: activated users returning within four weeks.
- Guardrails: unsupported-answer rate, query latency, and duplicate rate.

## 8. Validation plan

1. Observe 3–5 researchers performing a recent literature-discovery task.
2. Test terminology, filtering, and collection concepts using a clickable prototype.
3. Run a concierge search using existing records before building semantic retrieval.
4. Compare task completion and relevance judgments with the current workflow.

## 9. Roadmap

- Phase 1: structured search, filters, paper detail, and collections.
- Phase 2: trend explorer, saved searches, and exports.
- Phase 3: semantic retrieval and citation-grounded collection Q&A.

